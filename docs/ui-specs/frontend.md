# Frontend architecture

[简体中文](frontend.zh-CN.md)

## Screens

- **Order import.** Select a spreadsheet, submit it, and review the batch results. Failed rows show their source row numbers. Items waiting for barcode matching have their own status.
- **Open orders.** Show remaining demand, inventory allocation, and suggested locations. The order detail screen displays line items, accepts picking confirmations, and updates progress. Partially fulfilled orders continue to show remaining quantities.
- **Picking.** Find work by order number or product barcode. Before confirmation, show the order item, the physical stock item, its location, and the quantity. If several candidates match, retain the user's selection for server-side validation.
- **Receiving and returns.** Record arrivals and returns to stock in their respective workflows. Operators can scan or enter codes manually to look up products and locations. Receiving history reads saved inventory movements.
- **Procurement.** Show procurement tasks, supply progress, and expected arrivals. The fulfillment API provides warehouse picking quantities.

## Page state and shared functionality

Pages track search filters, the current order and product, scanner input, the selected location, and the quantity. A shared request layer handles API calls, spreadsheet uploads, and error formatting. Shared scanner handling processes barcode input. When the barcode changes, the frontend fetches fresh location and order item candidates so that the previous selection is cleared.

Order and inventory queries display current state. The frontend submits an inventory change after the operator confirms it and limits duplicate submissions while the request is in flight. The API validates the order item, stock identity, location, and available quantity, and enforces idempotency. Polling and refresh requests read server state. If a request times out or a refresh fails after confirmation, the saved operation identifier or movement can be used to verify the outcome.

The local inventory commit, external confirmation, and order completion are tracked separately. The frontend updates progress from each reported state, and inventory movements provide the source for history.

See [system architecture](../../architecture.md) for transactions, inventory synchronization, and allocation.
