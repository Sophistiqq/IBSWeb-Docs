# Authority to Load and Purchase Orders

Fuel procurement starts with a **Purchase Order (PO)** to a supplier and an **Authority to Load (ATL)** that connects
an approved Customer Order Slip's appointed POs to depot liftings.

[![Purchase Order lifecycle flowchart: Create PO, Post PO with no GL yet, optional Close PO, Product Transfer to change depot, Update Supplier SO#, and transition to Supplier Change Price.](images/flowchart-po.drawio.svg)](images/flowchart-po.drawio.svg)

*Select the flowchart to open it at full size. See [Receiving Reports](receiving-reports.md) for the price-update and lifting continuation.*

## Purchase Orders (PO)

### 1. Create a Purchase Order

Open **A. Payable → Purchase Order** and click **New** (`PurchaseOrderCreate` policy).

Fill in the form:

- **Type:** **Documented** (`PO0000000001` series) or **Undocumented** (`POU000000001` series).
- **Date and Trigger Date:** Order date and (for suppliers with price adjustment enabled) the date the price-adjustment
  window opens.
- **Type of Purchase:** `MOPS` or `SPOT` (stored uppercase).
- **Supplier:** Select the fuel supplier (auto-fills VAT/Tax settings).
- **Pickup Point (Port):** Depot or load port.
- **Product, Payment Terms, Quantity, and Price:** IBSWeb computes `Amount = Quantity × Price` and sets the initial
  **Final Price** equal to **Price** (4 decimal places).
- **Supplier SO# (optional)** and **Remarks (required)**.

Click **Create**. The PO is saved as **Pending**. If the supplier's master file has **Requires Price Adjustment = Yes**,
IBSWeb tracks the untriggered quantity; otherwise the order price is fixed.

### 2. Post the Purchase Order

Open the PO's **Print** page and click **Post** (`PurchaseOrderPost` policy). Status changes from **Pending** to
**Posted**, locking the order so it can be appointed on a COS and booked on an ATL.

**Accounting note:** Posting a Purchase Order writes **no General Ledger entries**. Inventory and Accounts Payable are
recorded only when fuel is lifted via a [Receiving Report](receiving-reports.md).

### 3. Update Price and Operations Manager approval

For suppliers whose pricing is finalized after ordering (common in fuel trading), you can submit an updated unit price
on a posted PO:

1. Click **Update Price** on the PO row (`PurchaseOrderUpdatePrice` policy) and enter the new unit price (must be
   positive and different from the current Final Price; cannot be submitted if the PO is already `For Approval of OM`).
2. IBSWeb records an unapproved actual-price update, sets PO status to **For Approval of OM**, and notifies Operations
   Managers.
3. An **Operations Manager** (`OperationManager`, `HeadApprover`, or `Admin`) opens the PO and clicks **Approve**.

In one step, OM approval:

- Updates the PO's **Final Price** and returns PO status to **Posted**.
- **Re-costs every Posted Receiving Report** linked to that PO (adding direct-delivery freight where applicable),
  recalculates inventory, and posts incremental (or decremental) GL adjustments:
  - **Purchase GL delta (`ModuleType = Purchase`, RR reference):** Inventory and Input VAT vs. AP Trade and mapped EWT.
  - **COGS GL delta (`ModuleType = Sales`, DR reference, for already-delivered DRs):** COGS vs. Inventory.
  - If the RR or DR period is already locked in **Posted Period**, the adjustment GL entry is dated the **1st day of the
    current open month** and a `UnitCost` **Locked Period Adjustment** is logged for the Comparative Report.
  - Sales Invoices and DR selling prices are not rewritten; only the cost side adjusts.

### 4. Other PO actions: Transfer, Supplier SO#, Close, Cancel, Void

- **Product Transfer** (`PurchaseOrderProductTransfer`): Updates the PO's **Pickup Point (Depot)** with an audit trail
  note.
- **Update Supplier SO#** (`PurchaseOrderUpdateSupplierSalesOrderNo`): Records or updates the supplier's sales order
  number after creation.
- **Close** (`PurchaseOrderClose`): Marks a `Posted` PO as **Closed** so no further liftings or appointments occur. A
  posted PO can be closed even if remaining unreceived quantity exists (when Operations expects no further lifting).
- **Cancel** (`PurchaseOrderCancel`): Cancels a `Pending` PO (`Status = Canceled`).
- **Void** (`Admin` only): Voids a `Posted` PO (`Status = Voided`). Blocked if referenced by any non-voided Receiving
  Report or any non-voided Trade Check Voucher.

*Note on automatic Sub-POs:* When a COS uses **Direct Delivery** with non-zero freight and its ATL is finalized, OM
approval of the COS automatically creates and posts a freight **Sub-PO** (using a letter suffix such as `A`, `B`) per
appointed PO.

---

## Authority to Load (ATL)

An **Authority to Load (ATL)** authorizes a supplier at a depot to load fuel against one or more COS appointed-supplier
allocations. ATLs write **no General Ledger entries**.

[![Authority to Load flowchart: Book ATL to reserve COS unreserved volume, create ATL record, finalize COS when all unreserved quantity is used, proceed through COS OM and FM approval, and feed ATL# into DR lifting and auto-created RRs.](images/flowchart-atl.drawio.svg)](images/flowchart-atl.drawio.svg)

*Select the flowchart to open it at full size.*

### 1. Book an ATL

Open **A. Payable → Authority To Load** and click **Book ATL** (`AuthorityToLoadCreate` policy).

1. Enter the **Booking Date** (defaults to today) and select the **Load Port (Pickup Point)**.
2. Select one or more appointed **Suppliers**.
   - **UPPI Supplier ATL# rule:** If the selected supplier is **UPPI**, you **must** enter the **UPPI Supplier ATL#**
     before saving.
3. Select the **COS** line(s) and enter the volume to book against each appointed supplier PO.
4. Click **Create**.

IBSWeb:

- Generates the ATL number (`FRI-{YYYY}-{N}`) and sets **Valid Until = Booking Date + 4 days**.
- Deducts the booked volume from each appointed supplier's unreserved quantity and creates ATL detail lines with full
  unserved quantity ready for Delivery Receipts.
- Marks a COS **ATL Finalized** once all of its appointed suppliers reach zero unreserved quantity, and transitions each
  selected COS to **For Approval of OM**.

### 2. Edit an ATL or update its validity date

- **Edit** (`AuthorityToLoadEdit`): Allowed only if **no detail line has been served** by a Delivery Receipt yet
  (`UnservedQuantity == Quantity`). Editing restores previous unreserved quantities, reapplies the updated lines,
  resets **Valid Until** to `Date + 4 days`, and sets affected COS records to `For Approval of OM`.
- **Update Validity Date** (`AuthorityToLoadUpdateValidUntil`): Extends or changes **Valid Until** on any ATL—even if
  partially served—without altering booked volumes.

ATLs do not have Cancel, Void, or Post actions. Once the COS receives OM and FM approval, continue to
[Delivery Receipt (DR)](../accounts-receivable/delivery-receipt.md).
