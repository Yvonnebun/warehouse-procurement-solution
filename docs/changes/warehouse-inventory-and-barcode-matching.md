# Warehouse inventory and barcode matching update / 库存和条码匹配文档更新

## English

This update describes inventory lookup, movement history, and the handling of conflicting style identifiers from the reviewed integration snapshot.

- **Functional specifications.** Added [warehouse stock and movements](../specs/warehouse-inventory.md#english) and [barcode matching](../specs/barcode-matching.md#english).
- **Architecture.** Updated the system architecture with the warehouse query model, local inventory allocation during import, and movement write and synchronization boundaries. [System architecture](../../architecture.md)
- **Frontend specifications.** Updated the stock and location views, movement filters, and confirmation and receipt interactions. [Frontend architecture](../ui-specs/frontend.md)
- **Verification and release.** Compared the documentation against the source implementation, specifications, and regression cases. This is a documentation update. The integration snapshot was the reference for behavior, and runtime rollout and device checks are outside this release.

## 简体中文

本次以已核对的集成版本为依据，更新库存查询、出入库流水和款号冲突匹配说明。

- **功能规格**。新增[仓库库存与流水](../specs/warehouse-inventory.md#简体中文)和[条码匹配](../specs/barcode-matching.md#简体中文)。
- **系统架构**。补充仓库查询模型、导入使用本地库存分配、流水记账和同步边界。参见[系统架构](../../architecture.zh-CN.md)。
- **前端规格**。补充库存与库位页面、流水筛选、提交确认和操作回执。参见[前端架构](../ui-specs/frontend.zh-CN.md)。
- **验证与发布**。对照源实现、规格和回归用例核对内容。本次发布范围为文档，应用上线和设备验收另行记录。
