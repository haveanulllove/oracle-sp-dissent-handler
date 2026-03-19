# 销售异议处理存储过程 (p_settle_dessent) 诊断总结

本项目记录了在处理销售异议结算时，存储过程 `p_settle_dessent` 出现“静默失败”（无输出、无报错、无数据）的排查思路与解决方案。

## 1. 核心问题描述
执行异议结算存储过程后，`out_result` 返回成功（或为空），但 `xs.t_s_settle_d` 等目标表没有插入任何负数冲销记录。

## 2. 三大核心原因排查

### 2.1 退货入库校验失败
存储过程内部会对异议捆包进行退货入库检查：
- **逻辑**：若 `xs.t_s_dessent_pack.putin_id` 为空，则视为未入库，程序直接 `RETURN`。
- **排查**：检查 `PUTIN_ID` 字段是否已填充。

### 2.2 游标关联断裂（最常见）
`c_settle` 游标涉及 5 张表的 `INNER JOIN`，任一环节不匹配都会导致整个循环不执行。
- **合同子项不一致**：异议单记录的是原合同子项 (`contract_subid2`)，而结算单记录的是当前结算子项。如果两者在后台不一致，`JOIN` 将失效。
- **提单号死锁**：代码要求 `jd.bill_id = dp.bill_id`。如果结算单对应的提单与异议时的提单不一致，无法匹配。

### 2.3 资源表记录丢失
游标关联了 `zy.t_r_resource`。如果相关资源已被核销、删除或 `PRODUCT_ID` 发生变更，关联也会失败。

## 3. 诊断 SQL
使用以下 `LEFT JOIN` 穿透查询，找出具体哪张表出现了 `NULL` 值：

```sql
SELECT 
    dp.dissent_id, dp.primary_pack_id,
    dd.contract_id2 AS 异议合同,
    jd.settle_id AS 结算单号,
    CASE WHEN dd.dissent_id IS NULL THEN '❌ 异议明细丢失'
         WHEN jd.settle_id IS NULL THEN '❌ 结算单/合同不匹配'
         WHEN res.product_id IS NULL THEN '❌ 资源表找不到'
         ELSE '✅ 匹配正常' END AS 诊断状态
FROM xs.t_s_dessent_pack dp
LEFT JOIN xs.t_s_dessent_d dd ON dp.seg_no = dd.seg_no AND dp.dissent_id = dd.dissent_id
LEFT JOIN zy.t_r_resource res ON res.seg_no = dd.seg_no AND res.product_id = dd.product_id
LEFT JOIN xs.t_s_settle_d jd ON jd.seg_no = dp.seg_no AND jd.bill_id = dp.bill_id AND jd.contract_id = dd.contract_id2
WHERE dp.primary_pack_id = '目标捆包号';
```

## 4. 解决方案
1. **数据修正**：确保异议单的合同子项与结算单完全一致。
2. **流程补录**：先完成退货入库流程，生成 `PUTIN_ID`。
3. **逻辑调整**：如业务允许，可考虑放宽提单号的死锁限制。
