# 仓储配货与采购协同

[English](README.md)

仓储配货与采购协同的架构文档，覆盖订单导入、条码匹配、仓库库存及流水查询、库存分配、扫码出入库、移库和采购进度查询。前端负责作业交互，FastAPI 负责业务校验和状态转换，PostgreSQL 保存订单与库存事实。

```mermaid
flowchart LR
    Frontend[前端] -->|查询、确认操作| API[配货 API]
    API -->|业务读写、登记查询任务| DB[(配货数据库)]
    Worker[商品资料任务进程] -->|领取任务、写回结果| DB
    Worker --> Catalog[外部商品资料源]
    API -->|提交后投递需同步的库存流水| Inventory[外部库存系统]
    API -->|交换采购数据| Procurement[采购服务]
    Procurement --> ProcurementDB[(采购数据库)]
```

- [系统架构](architecture.zh-CN.md)介绍模块职责、库存一致性、增量分配和故障恢复。
- [前端架构](docs/ui-specs/frontend.zh-CN.md)介绍页面职责、状态和 API 交互。
- [仓库库存与流水](docs/specs/warehouse-inventory.md#简体中文)说明库存数量口径、库位查询和流水筛选。
- [条码匹配](docs/specs/barcode-matching.md#简体中文)说明款号归属冲突时的匹配规则。
- [文档索引](docs/README.md)和[更新记录](docs/CHANGELOG.md)记录版本演进。
