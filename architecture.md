# System architecture

[简体中文](architecture.zh-CN.md)

## Components

- **Frontend.** Supports order import, open orders, scan-based receiving and picking, returns to stock, and procurement lookups. It holds the current operation's inputs and page state and provides dedicated views for stock, registered locations, and movement history.
- **Fulfillment API.** Organizes business logic into orders, spreadsheet import, product identification, inventory, allocation, picking, and returns. These modules use PostgreSQL transactions. The API returns remaining demand, available quantities, and suggested storage locations, and rechecks them when committing changes.
- **Product data worker.** Claims jobs from a durable queue, looks up external product data, and saves results. A separate workflow rematches order items and checks the order version and current product data before applying results.
- **External inventory system.** Receives local inventory movements and supplies snapshots for synchronization and reconciliation. The fulfillment service tracks confirmed stock and changes awaiting synchronization for warehouse operations and allocation.
- **Procurement service.** Maintains its own procurement plans, execution details, and receipts. The fulfillment service reads procurement progress and expected arrivals. Physically available stock determines how much can be picked.

## Orders, barcodes, and allocation

Order import parses spreadsheets and records a result for each row. Order items store demand and product identity. Barcodes are stored as strings to preserve leading zeros. A recognized supplied barcode takes priority. For the catalog that supports resolving style identifiers linked to multiple parent products, the resolver checks the complete product name and variant against the related official catalog records. It prefers a qualified candidate with the exact official style number and requires a unique barcode. Unresolved items remain pending for matching. [Barcode matching](docs/specs/barcode-matching.md#english)

Routine spreadsheet imports allocate against stored warehouse stock. Changes to order demand recalculate the affected pools, including an old pool released by a barcode change, and commit with the import.

Allocation applies the configured priorities to remaining demand and produces picking recommendations. Barcodes that can draw from the same stock belong to a common allocation pool. Routine inventory changes update the current results for affected pools. Order queries resolve each item to its current allocation, and historical runs and results remain available for traceability.

Matching, allocation, picking, and order completion have separate states. An order cancellation or change after picking can require stock to be returned. The inventory balance increases when the warehouse confirms the physical return.

## Warehouse queries

The warehouse query layer reads local stock, the registered location directory, current allocations, and the movement ledger. Stock results combine on-hand quantities and current allocations from the same query snapshot. Allocations are counted by the actual stock barcode, inventory item, and suggested location. Movement history reads committed events and pages by event time and movement ID. [Warehouse stock and movements](docs/specs/warehouse-inventory.md#english)

## Inventory writes and synchronization

This sequence applies to inventory operations configured for external synchronization.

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

Receiving, order picking, and returning stock begin by validating the product, physical storage location, and quantity. One local transaction records the stock balance, movement, related order or task state, and any required changes to the affected allocations. Calls to the external inventory system happen after commit and have their own status, such as pending, confirmed, or awaiting reconciliation. If a request times out, the original operation identifier helps determine whether it was already recorded. Snapshot synchronization preserves local changes that the external system has yet to confirm.

Standalone outbound operations and transfers are recorded locally. Their preview shows the expected effect and the submitted operation rechecks the inventory version. The stock change, movement records, and receipt commit together. Standalone outbound recalculates affected allocation pools. A transfer records linked movement out and in and updates the suggested location for affected open picks, preserving recorded pick locations. Stock for a transferred barcode stays under local control until it has been reconciled for external synchronization.

Background jobs can prepare results before checking versions again at write time. Routine inventory operations coordinate around the affected allocation pools, barcodes, and orders. Full rebuilds, changes to barcode equivalence groups, and some batch operations use broader transaction protections and can contend with routine receiving or picking.

## Recovery

- **Request timeout.** Look up the original operation identifier or inventory movement before deciding whether to resume with the same identifier.
- **Unclear external result.** Keep the local commit and delivery attempt. Verify the external state before continuing.
- **Interrupted background job.** Resume from the durable job or checkpoint and verify whether order or product data has changed.
- **Allocation repair.** Rebuild derived allocations from current demand and stock while preserving the history of picking, returns, and inventory movements.

See [frontend architecture](docs/ui-specs/frontend.md) for screens and interaction boundaries.
