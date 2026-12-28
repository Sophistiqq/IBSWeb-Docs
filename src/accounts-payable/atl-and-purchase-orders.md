# Authority to Load and Purchase Orders

Fuel procurement starts with a **Purchase Order (PO)** to a supplier and an **Authority to Load (ATL)** that connects
an approved Customer Order Slip's appointed POs to depot liftings.

[![Purchase Order lifecycle flowchart: Create PO, Post PO with no GL yet, optional Close PO, Product Transfer to change depot, Update Supplier SO#, and transition to Supplier Change Price.](images/flowchart-po.drawio.svg)](images/flowchart-po.drawio.svg)

*Select the flowchart to open it at full size. See [Receiving Reports](receiving-reports.md) for the price-update and lifting continuation.*

## Purchase Orders (PO)

### 1. Create a Purchase Order

Open **A. Payable → Purchase Order** and click **New**.

Fill in the form:

- **Type:** **Documented** or **Undocumented**.
- **Date and Trigger Date:** Order date and (for suppliers with price adjustment enabled) the date the price-adjustment
  window opens.
- **Type of Purchase:** **MOPS** or **SPOT**.
- **Supplier:** Select the fuel supplier (auto-fills VAT and tax settings).
- **Pickup Point (Port):** Depot or load port.
- **Product, Payment Terms, Quantity, and Price:** IBS computes the total amount (Quantity × Price) and sets the
  initial final price equal to the order price.
- **Supplier SO# (optional)** and **Remarks (required)**.

Click **Create** to save the PO as **Pending**.

### 2. Post the Purchase Order

Open the PO's **Print** page and click **Post**. Status moves from **Pending** to **Posted**, locking the order so it
can be appointed on a COS and booked on an ATL.

**Accounting note:** Posting a Purchase Order writes **no General Ledger entries**. Inventory and Accounts Payable are
recorded only when fuel is lifted via a [Receiving Report](receiving-reports.md).

### 3. Update Price and Operations Manager approval

When a supplier finalizes or updates the unit price after ordering:

1. Click **Update Price** on the PO row and enter the new unit price.
2. Status moves to **For Approval of OM**, and Operations Managers are notified.
3. An **Operations Manager** (or Head Approver / Admin) opens the PO and clicks **Approve**.

Approval updates the PO's final price, returns status to **Posted**, and automatically re-costs any **already-posted
Receiving Reports** for that PO—posting the cost adjustment to Inventory, Input VAT, AP Trade, EWT, and COGS in the
[General Ledger](../accounting-and-reports/general-ledger.md) (dated the 1st of the current open month if the original
month is locked). Sales Invoices and DR selling prices are not changed.

### 4. Other PO actions: Transfer, Supplier SO#, Close, Cancel, Void

- **Product Transfer:** Updates the PO's Pickup Point (depot) with an audit note.
- **Update Supplier SO#:** Records or updates the supplier's sales order reference.
- **Close:** Marks a **Posted** PO as **Closed** so no further liftings occur (can be closed even if remaining volume
  exists when no further lifting is expected).
- **Cancel:** Cancels a **Pending** PO.
- **Void** (Admin only): Voids a **Posted** PO (blocked if referenced by any active Receiving Report or Trade Check
  Voucher).

*Note on automatic freight Sub-POs:* When a **Direct Delivery** COS with freight and a finalized ATL is approved by the
Operations Manager, IBS automatically creates and posts a freight Sub-PO for each appointed supplier PO.

---

## Authority to Load (ATL)

An **Authority to Load (ATL)** authorizes a supplier at a depot to load fuel against one or more COS appointed-supplier
allocations. ATLs write **no General Ledger entries**.

[![Authority to Load flowchart: Book ATL to reserve COS unreserved volume, create ATL record, finalize COS when all unreserved quantity is used, proceed through COS OM and FM approval, and feed ATL# into DR lifting and auto-created RRs.](images/flowchart-atl.drawio.svg)](images/flowchart-atl.drawio.svg)

*Select the flowchart to open it at full size.*

### 1. Book an ATL

Open **A. Payable → Authority To Load** and click **Book ATL**.

1. Enter the **Booking Date** (defaults to today) and select the **Load Port (Pickup Point)**.
2. Select one or more appointed **Suppliers**. If **UPPI** is selected, entering the **UPPI Supplier ATL#** is
   required.
3. Select the **COS** line(s) and enter the volume to book against each appointed supplier PO.
4. Click **Create**.

IBS generates the ATL number, sets **Valid Until = Booking Date + 4 days**, reserves the volume against each appointed
PO, marks a COS **ATL Finalized** once all of its appointed supplier quantities are reserved, and moves the COS to
**For Approval of OM**.

### 2. Edit an ATL or update its validity date

- **Edit:** Allowed only while no line has been served by a Delivery Receipt yet. Reapplies volumes, resets validity to
  4 days from the booking date, and routes the COS to **For Approval of OM**.
- **Update Validity Date:** Extends or updates **Valid Until** on any ATL—even if partially served—without altering
  booked volumes.

Once the COS completes OM and FM approval, continue to [Delivery Receipt (DR)](../accounts-receivable/delivery-receipt.md).
