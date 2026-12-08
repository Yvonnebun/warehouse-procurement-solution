# Warehouse Procurement Solution

[简体中文](README.zh-CN.md)

Architecture documentation for warehouse fulfillment and procurement. It covers order import, barcode identification, inventory allocation, scan-based receiving and picking, returns to stock, and procurement tracking. The frontend supports warehouse tasks, FastAPI validates operations and manages state transitions, and PostgreSQL stores order and inventory records.

```mermaid
flowchart LR
    Frontend[Frontend] -->|Query and confirm operations| API[Fulfillment API]
    API -->|Read and write records, queue lookups| DB[(Fulfillment database)]
    Worker[Product data worker] -->|Claim jobs and save results| DB
    Worker --> Catalog[External product data sources]
    API -->|Send inventory movements after commit| Inventory[External inventory system]
    API -->|Exchange procurement data| Procurement[Procurement service]
    Procurement --> ProcurementDB[(Procurement database)]
```

- [System architecture](architecture.md) covers component responsibilities, inventory consistency, incremental allocation, and recovery.
- [Frontend architecture](docs/ui-specs/frontend.md) covers screens, page state, and API interactions.
- [Documentation index](docs/README.md) and [changelog](docs/CHANGELOG.md) provide navigation and release history.
