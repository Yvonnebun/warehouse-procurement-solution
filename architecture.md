# System architecture

[简体中文](architecture.zh-CN.md)

## Components

- **Frontend.** Supports order import, open orders, scan-based receiving and picking, returns to stock, and procurement lookups. It holds the current operation's inputs and page state.
- **Fulfillment API.** Organizes business logic into orders, spreadsheet import, product identification, inventory, allocation, picking, and returns. These modules use PostgreSQL transactions. The API returns remaining demand, available quantities, and suggested storage locations, and rechecks them when committing changes.
- **Product data worker.** Claims jobs from a durable queue, looks up external product data, and saves results. A separate workflow rematches order items and checks the order version and current product data before applying results.
- **External inventory system.** Receives local inventory movements and supplies snapshots for synchronization and reconciliation. The fulfillment service tracks confirmed stock and changes awaiting synchronization for warehouse operations and allocation.
- **Procurement service.** Maintains its own procurement plans, execution details, and receipts. The fulfillment service reads procurement progress and expected arrivals. Physically available stock determines how much can be picked.

## Orders, barcodes, and allocation

Order import parses spreadsheets and records a result for each row. Order items store demand and product identity. Barcodes are stored as strings to preserve leading zeros. Product matching prioritizes explicit barcodes or candidates supported by attributes such as style, color, and size. Items with insufficient evidence or conflicting candidates remain pending for review.

Allocation applies the configured priorities to remaining demand and produces picking recommendations. Barcodes that can draw from the same stock belong to a common allocation pool. Routine inventory changes update the current results for affected pools. Order queries resolve each item to its current allocation, and historical runs and results remain available for traceability.

Matching, allocation, picking, and order completion have separate states. An order cancellation or change after picking can require stock to be returned. The inventory balance increases when the warehouse confirms the physical return.

## Inventory writes and synchronization

```mermaid
sequenceDiagram
    participant F as Frontend
    participant A as Fulfillment API
    participant D as Fulfillment database
    participant I as External inventory system
    F->>A: Confirm the operation and send its identifier
    A->>D: Recheck state and commit stock, fulfillment records, and pending movements
    D-->>A: Return the local commit result
    Note over A,I: Delivery runs after the local commit and can resume through synchronization
    A->>I: Send the inventory movement
    alt A definitive response arrives
        I-->>A: Return the processing result
        A->>D: Record confirmation or failure
    else Timeout or unclear result
        A->>D: Mark for reconciliation
    end
```

Receiving, picking, and returning stock begin by validating the product, physical storage location, and quantity. One local transaction records the stock balance, movement, related order or task state, and any required changes to the affected allocations. Calls to the external inventory system happen after commit and have their own status, such as pending, confirmed, or awaiting reconciliation. If a request times out, the original operation identifier helps determine whether it was already recorded. Snapshot synchronization preserves local changes that the external system has yet to confirm.

Background jobs can prepare results before checking versions again at write time. Routine inventory operations coordinate around the affected allocation pools, barcodes, and orders. Full rebuilds, changes to barcode equivalence groups, and some batch operations use broader transaction protections and can contend with routine receiving or picking.

## Recovery

- **Request timeout.** Look up the original operation identifier or inventory movement before deciding whether to resume with the same identifier.
- **Unclear external result.** Keep the local commit and delivery attempt. Verify the external state before continuing.
- **Interrupted background job.** Resume from the durable job or checkpoint and verify whether order or product data has changed.
- **Allocation repair.** Rebuild derived allocations from current demand and stock while preserving the history of picking, returns, and inventory movements.

See [frontend architecture](docs/ui-specs/frontend.md) for screens and interaction boundaries.
