# Warehouse Procurement Solution

[简体中文](README.zh-CN.md)

Architecture documentation for warehouse fulfillment and procurement. It covers order import, barcode matching, warehouse stock and movement history, inventory allocation, scan-based receiving and picking, transfers, and procurement tracking. The frontend supports warehouse tasks, FastAPI validates operations and manages state transitions, and PostgreSQL stores order and inventory records.

```mermaid
flowchart LR
    Frontend[Frontend] -->|Query and confirm operations| API[Fulfillment API]
    API -->|Read and write records, queue lookups| DB[(Fulfillment database)]
    Worker[Product data worker] -->|Claim jobs and save results| DB
    Worker --> Catalog[External product data sources]
    API -->|Send movements that require external sync after commit| Inventory[External inventory system]
    API -->|Exchange procurement data| Procurement[Procurement service]
    Procurement --> ProcurementDB[(Procurement database)]
```

- [System architecture](architecture.md) covers component responsibilities, inventory consistency, incremental allocation, and recovery.
- [Frontend architecture](docs/ui-specs/frontend.md) covers screens, page state, and API interactions.
- [Warehouse stock and movements](docs/specs/warehouse-inventory.md#english) explains stock counts, location lookup, and movement filters.
- [Barcode matching](docs/specs/barcode-matching.md#english) explains how the resolver handles conflicting style identifiers.
- [Documentation index](docs/README.md) and [changelog](docs/CHANGELOG.md) provide navigation and release history.
