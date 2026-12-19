# Warehouse stock and movements / 仓库库存与流水

[English](#english) · [简体中文](#简体中文)

## English

### Stock lookup

Search by partial product name with optional color and model, by barcode, or by storage location. The model filter reads saved specifications, style numbers, sizes, and SKUs. Color and model filters apply to the same stock item. Barcode lookups use the scan resolver and saved barcode equivalence groups. Results are grouped by the actual stock barcode and item identity, with positive stock at physical locations. Pagination is by product, and each result includes every location matching the search.

At each location, **on hand** is the recorded stock including items allocated to open orders. **Allocated** counts current, outstanding allocations to that stock item at that location. **Available** is on hand minus allocated, with a minimum of zero. A product's available total sums its location-level available quantities within the search. Looking up stock reads these records without triggering allocation or external inventory synchronization.

The location directory lists registered physical locations, including empty ones, and supports lookup by location code, rack name, or scan code. The operator can browse the stock at a location directly from the directory. New location registration commits the directory entries and audit together, and a conflict rejects the whole registration batch.

### Movement history

Search the movement ledger by product name, barcode, location, business type, and time range. Results are ordered newest first by event time and movement ID. Date filters run from the start of the selected local date up to the start of the day after the selected end date. Movement types distinguish ordinary receiving, returns to stock, order picks, standalone outbound, adjustments, outbound location corrections, and transfers. The transfer filter includes the source and destination entries. Inbound and outbound direction filters are for non-transfer entries.

History shows the recorded product, location, signed quantity, and original event time. Operator, order reference, and remarks use stored movement snapshots where available. Some older entries can recover those details from the related order task or operation audit. Unavailable fields remain empty. Synchronization attempts are tracked separately from business movements.

### Standalone outbound and transfers

These operations are available when enabled. Standalone outbound may consume allocated stock after the operator confirms the displayed impact. The transaction recalculates affected allocation pools. A transfer moves the same item between physical locations and records both sides under one operation identifier. It updates suggested locations for outstanding picks while preserving the locations already picked. Both operations post to the local ledger, and repeating the same operation identifier with the same request returns the original receipt.

[System architecture](../../architecture.md) · [Frontend architecture](../ui-specs/frontend.md)

## 简体中文

### 库存查询

支持按部分商品名及可选颜色、型号查询，也支持按条码或库位查询。型号过滤读取已保存的规格、款号、尺码和 SKU，颜色与型号条件作用于同一库存商品。条码查询复用扫码解析和已保存的等价条码组。结果按实际库存条码和商品身份归组，展示实际库位的正数库存。分页以商品为单位，各结果包含符合条件的所有库位。

每个库位的**账面**是在库记录，包含已分配给未完成订单的商品。**已分配**是当前仍有效、落在该商品与库位上的剩余分配。**可用**为账面减已分配，最低为零。商品可用总数为本次查询中各库位可用量之和。查询只读取这些记录，不触发重新分配或外部库存同步。

库位目录列出已登记的实际库位，包含空库位，支持按库位编号、货架名或扫描码查询。操作人可从目录直接查看该库位库存。新库位登记将目录与审计一并提交，任一冲突会拒绝整批登记。

### 出入库及移库流水

支持按商品名、条码、库位、业务类型和时间范围查询。结果按发生时间及流水编号倒序返回。日期筛选从所选开始日的本地零点起，到结束日次日本地零点前。流水类型区分普通入库、退回上架、订单出库、普通出库、库存调整、出库库位纠正和移库。移库筛选同时包含转出和转入，入库与出库方向筛选读取非移库流水。

流水展示记录的商品、库位、带方向的件数和原始发生时间。操作人、关联订单和备注优先使用已保存的流水快照，部分旧记录可从对应订单任务或操作审计补读。无法核实的字段留空。同步投递尝试与实物流水分别记录。

### 普通出库与移库

功能启用时，普通出库可在操作人确认预览的分配影响后使用已分配库存，并在同一事务重算受影响的分配池。移库将同一商品在两个实际库位间移动，以同一操作标识记录转出和转入。移库更新未完成拣货的建议库位，保留已执行的拣货位置。两种操作均在本地记账，以相同操作标识重试相同请求时返回原回执。

[系统架构](../../architecture.zh-CN.md) · [前端架构](../ui-specs/frontend.zh-CN.md)
