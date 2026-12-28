# Customer Order Slip (COS)

The **Customer Order Slip (COS)** is the starting point of every fuel sale. It records the customer, fuel product,
volume, agreed selling price, freight, commission, and supporting documents, then routes the order through commercial,
supply, operations, and finance approvals before delivery can begin.

[![Customer Order Slip flowchart: Create COS, Marketing approval, CNC Manager approval, Appoint or Reappoint Supplier, Book ATL, OM approval, and FM approval to For DR.](images/flowchart-cos.drawio.svg)](images/flowchart-cos.drawio.svg)

*Select the flowchart to open it at full size.*

## 1. Create a COS

Open **A. Receivable → Customer Order Slip** and click **New** (`CustomerOrderSlipCreate` department policy).

Complete the form sections:

- **Delivered To:** Select the active **Customer** (auto-fills address, TIN, payment terms, station code, and any
  default commissionee/rate from the Customer master file), select the **Product**, and enter the **Customer PO No.**
- **Volume and Pricing:** Enter **Quantity** (liters), **Delivered Price** (per liter, 4 decimal places), and
  **Freight**. IBSWeb computes VAT and **Total Amount** (`Quantity × Delivered Price`).
- **Commission:** Set **Has Commission** to Yes or No. If the customer has a default commissionee configured, IBSWeb
  pre-selects Yes with the default commissionee and rate; adjust if needed.
- **Who and Why:** Select the **Account Specialist**, enter **Remarks**, and upload **at least one supporting
  attachment**. IBSWeb refuses to create a COS without an attachment.

When you click **Create**:

- IBSWeb generates the COS number (`COS0000000001` series) and sets **Balance Quantity** equal to **Quantity**.
- Status becomes **For Approval of Marketing**.
- **Expiration Date** is set automatically from the creation date (Philippine time):
  - **Standard customers:** +7 days.
  - **GASSO FUEL TRADING:** +14 days.
  - **NPC:** No expiration date.

The COS writes **no General Ledger entries** on creation or approval.

## 2. Marketing and CNC approvals

1. **Marketing Approval** (`MarketingSupervisor`, `HeadApprover`, or `Admin`): Open the COS preview and click
   **Approve**. You may optionally override **Terms** and add **Finance Instructions**. Status moves to
   **For Approval of CNC**.
2. **CNC Approval** (`CncManager`, `HeadApprover`, or `Admin`): Open the COS preview to review the order alongside the
   customer's displayed **Available Credit Limit** (`Credit Limit As Of Today` minus current-month DR totals and active
   unexpired `For DR` COS totals). Click **Approve** (with optional Terms/Finance Instructions override). Status moves
   to **Created**.

*Note: Available Credit Limit is displayed for reviewer decision-making and does not hard-block creation or approval.
Finance Manager (`FinanceManager`) can also approve a COS currently in `For Approval of CNC`.*

## 3. Appoint Supplier

With commercial approvals complete (`Created`), open the COS row actions and click **Appoint Supplier**
(`CustomerOrderSlipAppointSupplier` policy).

1. Select the **Pickup Point** (depot / load port).
2. Choose the **Delivery Option**:
   - **For Pick Up By Hauler:** A hauler picks up the fuel; hauler and freight details are finalized at DR creation.
   - **For Pick Up By Client:** The customer arranges pickup; IBSWeb clears the hauler and sets freight to `0`.
   - **Direct Delivery:** The supplier delivers directly. Enter **Freight** and **Sub-PO Remarks**; these are used to
     auto-generate a freight Sub-PO upon OM approval.
3. Select one or more active trade **Suppliers**, then select one or more posted **Purchase Orders (POs)** per supplier
   and assign volumes. Changing the supplier list clears the PO selection because available POs depend on the chosen
   suppliers.

Clicking **Appoint** saves one appointed-supplier allocation per PO (each starting with full unreserved and unserved
quantity) and moves the COS to **For ATL Booking**.

## 4. Book ATL, OM Approval, and FM Approval

1. **Book ATL:** Open **A. Payable → Authority To Load → Book ATL** to reserve volume against the appointed PO(s). When
   all appointed suppliers on the COS reach zero unreserved quantity, IBSWeb marks the COS **ATL Finalized** and moves
   its status to **For Approval of OM**. See
   [Authority to Load and Purchase Orders](../accounts-payable/atl-and-purchase-orders.md).
2. **Operations Manager (OM) Approval** (`OperationManager`, `HeadApprover`, or `Admin`): Open the COS preview, enter
   an optional OM reason, and click **Approve**. Status moves to **For Approval of FM**.
   - **Automatic freight Sub-PO:** If the COS uses **Direct Delivery**, has non-zero **Freight**, and is **ATL
     Finalized**, OM approval automatically creates and immediately **posts** one freight Sub-PO per appointed supplier
     PO using the freight rate as the unit price.
3. **Finance Manager (FM) Approval** (`FinanceManager`, `HeadApprover`, or `Admin`): Open the COS preview, optionally
   adjust **Terms** or **Finance Instructions**, and click **Approve**. Status moves to **For DR**.

The COS is now ready for [Delivery Receipt (DR)](delivery-receipt.md) creation. As DRs consume the COS volume,
**Balance Quantity** decreases until it reaches `0` (**Completed**). When the final DR is marked delivered, the COS is
flagged **IsDelivered**.

## Edits, reappointment, price changes, and closing

- **Edit COS** (`CustomerOrderSlipEdit` policy): Changing **Product** or **Quantity** (when status is not `Created`)
  resets status to **For Approval of Marketing**, clears depot, all approvals, ATL finalization, and expiration date,
  deletes all appointed suppliers, and notifies Trade & Supply, CNC, and Finance. Editing other fields keeps approvals
  intact.
- **Reappoint Supplier** (`CustomerOrderSlipReAppointSupplier` policy): Replaces appointed suppliers, clears OM/FM
  approvals, ATL finalization, and expiration date, and resets status to **For ATL Booking**.
- **Change Price** (`CustomerOrderSlipChangePrice` policy): Updates **Delivered Price** (4 decimals) and **Total
  Amount** (optional attachment), notifies OM and CNC, and recalculates linked non-canceled/non-voided DRs. For
  already-delivered DRs, posts incremental/decremental GL adjustments (dated the 1st of the current open month if the
  DR's delivery period is locked) and logs a `SellingPrice` Locked Period Adjustment.
- **Change Commission** (`CustomerOrderSlipChangeCommission` policy): Updates commissionee/rate on the COS and linked
  DRs. For already-delivered DRs, posts GL commission differences and logs a `Commission` Locked Period Adjustment if
  the period is locked.
- **Disapprove** (any approver role: `MarketingSupervisor`, `CncManager`, `OperationManager`, `FinanceManager`,
  `HeadApprover`, `Admin`): Sets status to **Disapproved** (terminal).
- **Close** (`CustomerOrderSlipClose` policy): Sets status to **Closed** when remaining volume will no longer be
  delivered.
- **Expiration** (automatic daily job `/api/daily-service`): Moves active COS records past their **Expiration Date** to
  **Expired**, recording their prior status in **Remarks**.

*Watch out:* Editing **Product** or **Quantity** while a COS sits at **Created** (post-CNC approval, before supplier
appointment) does **not** trigger the Marketing reset. Also, resetting via Edit or Reappoint clears the expiration date
without recalculating a new one.
