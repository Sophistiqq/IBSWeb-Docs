# Customer Order Slip (COS)

The **Customer Order Slip (COS)** is the starting point of every fuel sale. It records the customer, fuel product,
volume, agreed selling price, freight, commission, and supporting documents, then routes the order through commercial,
supply, operations, and finance approvals before delivery can begin.

[![Customer Order Slip flowchart: Create COS, Marketing approval, CNC Manager approval, Appoint or Reappoint Supplier, Book ATL, OM approval, and FM approval to For DR.](images/flowchart-cos.drawio.svg)](images/flowchart-cos.drawio.svg)

*Select the flowchart to open it at full size.*

## 1. Create a COS

Open **A. Receivable → Customer Order Slip** and click **New**.

Complete the form sections:

- **Delivered To:** Select the active **Customer** (auto-fills address, TIN, payment terms, station code, and any
  default commission details), select the **Product**, and enter the **Customer PO No.**
- **Volume and Pricing:** Enter **Quantity** (liters), **Delivered Price** (per liter), and **Freight**. IBS
  computes VAT and **Total Amount** (Quantity × Delivered Price).
- **Commission:** Select whether the order has a commission. If the customer has a default commissionee on file,
  IBS pre-fills the commissionee and rate.
- **Who and Why:** Select the **Account Specialist**, enter **Remarks**, and upload **at least one supporting
  attachment** (mandatory—the system blocks creation without an attachment).

When saved:

- IBS generates the COS number and sets the undelivered balance equal to the ordered quantity.
- Status becomes **For Approval of Marketing**.
- **Expiration Date** is set automatically from creation: **7 days** by default (**14 days** for GASSO FUEL TRADING;
  no expiration date for NPC).

No General Ledger entries are recorded when creating or approving a COS.

## 2. Marketing and CNC approvals

1. **Marketing Approval** (Marketing Supervisor, Head Approver, or Admin): Reviews the COS preview, optionally updates
   payment terms or adds Finance Instructions, and clicks **Approve**. Status moves to **For Approval of CNC**.
2. **CNC Approval** (CNC Manager, Finance Manager, Head Approver, or Admin): Reviews the order alongside the customer's
   displayed available credit limit (shown as guidance for credit review) and clicks **Approve**. Status moves to
   **Created**.

## 3. Appoint Supplier

Once commercially approved (**Created**), open the COS actions and click **Appoint Supplier**:

1. Select the **Pickup Point** (depot / load port).
2. Choose the **Delivery Option**:
   - **For Pick Up By Hauler:** A hauler lifts the fuel; hauler and freight details are set on the Delivery Receipt.
   - **For Pick Up By Client:** The client arranges pickup; freight is set to zero.
   - **Direct Delivery:** The supplier delivers directly. Enter **Freight** and **Sub-PO Remarks** so a freight Sub-PO
     can be auto-generated upon Operations Manager approval.
3. Select one or more active trade **Suppliers**, then select one or more posted **Purchase Orders** per supplier and
   allocate volumes. Changing the supplier selection clears the PO list because available POs depend on the chosen
   suppliers.

Clicking **Appoint** saves the supplier allocations and moves the COS to **For ATL Booking**.

## 4. Book ATL, OM Approval, and FM Approval

1. **Book ATL:** Open **A. Payable → Authority To Load → Book ATL** to reserve volume against the appointed PO(s). When
   all appointed supplier quantities are reserved, the COS is marked **ATL Finalized** and moves to **For Approval of
   OM**. See [Authority to Load and Purchase Orders](../accounts-payable/atl-and-purchase-orders.md).
2. **Operations Manager (OM) Approval** (Operations Manager, Head Approver, or Admin): Reviews the COS, enters an
   optional reason, and clicks **Approve**. Status moves to **For Approval of FM**.
   - **Automatic freight Sub-PO:** For **Direct Delivery** orders with freight and a finalized ATL, OM approval
     automatically creates and posts a freight Sub-PO per appointed supplier PO.
3. **Finance Manager (FM) Approval** (Finance Manager, Head Approver, or Admin): Reviews the COS, optionally updates
   terms or Finance Instructions, and clicks **Approve**. Status moves to **For DR**.

The order is now ready for [Delivery Receipt (DR)](delivery-receipt.md) creation. As DRs draw down the ordered volume,
the COS moves to **Completed** once its remaining balance reaches zero.

## Edits, reappointment, price changes, and closing

- **Edit COS:** Changing **Product** or **Quantity** resets the order to **For Approval of Marketing**, clears the
  depot, all prior approvals, ATL finalization, and appointed suppliers, and notifies Trade & Supply, CNC, and Finance.
  Editing other fields leaves approvals intact.
- **Reappoint Supplier:** Replaces the appointed suppliers, clears OM/FM approvals and ATL finalization, and returns
  the COS to **For ATL Booking**.
- **Change Price:** Updates the selling price and total amount (with optional attachment), notifies OM and CNC, and
  recalculates linked active DRs. For deliveries already marked delivered, IBS posts the price difference to the
  General Ledger (dated the 1st of the current open month if the delivery month is locked).
- **Change Commission:** Updates the commissionee or rate on the COS and linked DRs, posting commission differences to
  the General Ledger for deliveries already marked delivered.
- **Disapprove:** Any approver can disapprove a pending COS, moving it to **Disapproved**.
- **Close:** Closes a COS when no further deliveries are expected.
- **Expiration:** Active orders past their expiration date are automatically moved to **Expired** by the daily
  expiration process.
