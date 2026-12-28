# Delivery Receipt (DR)

The **Delivery Receipt (DR)** tracks the physical movement of fuel from the depot to the customer. It connects the
approved **Customer Order Slip (COS)** and **Authority to Load (ATL)** on the receivable side to the auto-generated
**Receiving Report (RR)** on the payable side—and it is the document that posts fuel sales, cost of goods sold,
freight, and commission to the General Ledger.

[![Delivery Receipt flowchart: Create DR, OM freight check, Record Lifting Date auto-generating RRs, Mark As Delivered posting Sales, Inventory, Freight, and Commission GL entries, plus COS/DR price, commission, and freight sub-processes.](images/flowchart-dr.drawio.svg)](images/flowchart-dr.drawio.svg)

*Select the flowchart to open it at full size.*

## 1. Create a Delivery Receipt

You need a COS in **For DR** status with remaining balance and an active ATL with unserved volume. Open **A. Receivable
→ Delivery Receipt** and click **New** (`DeliveryReceiptsCreate` policy).

*Note: If an Administrator or month-end workflow has locked DR creation (`LockTheCreationOfDr`), the New form is
blocked until an authorized user unlocks it via the notification prompt.*

Fill in the form:

- **Type and Date:** Choose **Documented** (`DR0000000001` series) or **Undocumented** (`DRU000000001` series) and the
  DR date.
- **Manual DR#:** Enter the preprinted delivery receipt number. Active Manual DR numbers must be unique.
- **Customer:** Select the customer (auto-fills address and TIN).
- **DR Details:** Add one or more detail lines pairing a **COS**, **PO**, **ATL**, and **Quantity** (cannot exceed
  remaining ATL unserved volume or COS balance). One DR can span multiple POs from different suppliers under the same
  COS and ATL; total quantity, amount, freight, and commission aggregate across lines.
- **Hauler and Transport:** Enter the **Hauler**, **Driver**, **Plate No.**, **Freight** rate, and **ECC** (extra
  charges), according to the COS delivery option.

Click **Create**. IBSWeb deducts the quantities from the COS and ATL and checks the freight rate against the COS:

- **Freight matches the COS:** Status becomes **Pending Delivery** immediately.
- **Freight differs from the COS:** Status becomes **For Approval of OM**. Delivery cannot proceed until the Operations
  Manager approves it.

## 2. Operations Manager approval (only if freight changed)

If the DR entered **For Approval of OM**, an **Operations Manager** (`OperationManager`, `HeadApprover`, or `Admin`)
opens the DR's **Preview** page and clicks **Approve**. Status moves to **Pending Delivery**.

## 3. Record Lifting Date (auto-creates Receiving Reports)

Once the truck lifts fuel at the depot, open the DR actions menu and click **Record Lifting Date**
(`DeliveryReceiptsRecordLiftingDate` policy).

- Enter the actual **Lifting Date**. Non-Admin users cannot enter a date inside a locked `DeliveryReceipt` posted
  period.
- This action can only be performed **once** per DR (`HasReceivingReport` prevents duplicates).
- IBSWeb groups the DR's detail lines by **Purchase Order** and automatically creates **one already-posted Receiving
  Report (RR) per distinct PO**. A DR lifting against three POs produces three RRs, each immediately posting its own
  Inventory, Input VAT, AP Trade, and EWT entries and updating the PO's received quantity. See
  [Receiving Reports](../accounts-payable/receiving-reports.md).

## 4. Mark As Delivered (posts sales and cost GL)

When the customer receives the fuel, open the DR actions menu and click **Mark As Delivered**
(`DeliveryReceiptsMarkAsDelivered` policy).

- Enter the **Delivered Date**. Non-Admin users cannot enter a delivered date **more than 2 days in the past** (Admin
  bypasses this 2-day window).
- IBSWeb performs four actions inside one transaction:
  1. Sets DR status to **For Invoicing** and stamps the delivery and posting metadata.
  2. Marks the linked COS as **IsDelivered** if its full quantity is now consumed (`Completed`).
  3. Records the fuel outflow in **Inventory** (`FilprideInventories`).
  4. Writes the complete fuel-sale **General Ledger** entries dated on `DeliveredDate`:
     - **Sales & AR:** Dr AR Trade (`101020100`, customer sub-account), Dr AR CWT (`101020200`) / AR CWV (`101020300`)
       if applicable; Cr product **Sales** (`401010100`–`401010400`) and Output VAT (`201030100`) if vatable.
     - **COGS & Inventory:** Dr product **COGS** (`501010100`–`501010400`); Cr product **Inventory**
       (`101040100`–`101040400`).
     - **Freight & ECC** (if any): Dr **COGS – Freight** (`502010x00`) and Input VAT (`101060200`, if hauler is
       vatable); Cr **AP Hauling Payable** (`201010300`, hauler sub-account) and mapped EWT if hauler is withheld.
     - **Commission** (if any): Dr **COGS – Commission** (`503010x00`, gross); Cr **AP Commission Payable**
       (`201010200`, commissionee sub-account) and mapped EWT if commissionee is withheld.

From **For Invoicing**, proceed to [Sales and Service Invoices](invoices.md).

## Edits, hauler/freight changes, cancel, and void

- **Edit** (`DeliveryReceiptsEdit` policy): Available before delivery while the period is open. Restores prior COS/ATL
  quantities, applies the new lines, and re-runs the freight check against the COS.
- **Change Hauler / Freight** (`DeliveryReceiptsChangeHaulerFreight` policy): Updates the hauler, freight rate, and
  freight amount. If the DR is already delivered, IBSWeb posts the freight GL difference (dated the 1st of the current
  month if the `DeliveryReceipt` period is locked) and logs a `Freight` Locked Period Adjustment.
- **Cancel** (`DeliveryReceiptsCancel` policy): Cancels an undelivered DR, restores COS and ATL quantities, voids any
  connected posted RRs, and appends `x` to the Manual DR# so the number can be reused.
- **Void** (`Admin` only): There is **no Unpost** action for a delivered DR. To reverse a delivered DR, an Admin voids
  it—reversing its GL entries (dated today), voiding its inventory movement and connected RRs, restoring COS and ATL
  quantities, and appending `x` to the Manual DR#.

See [General Ledger and posting map](../accounting-and-reports/general-ledger.md) for the exact account numbers.
