# Delivery Receipt (DR)

The **Delivery Receipt (DR)** tracks the physical movement of fuel from the depot to the customer. It connects the
approved **Customer Order Slip (COS)** and **Authority to Load (ATL)** on the receivable side to the auto-generated
**Receiving Report (RR)** on the payable side—and it is the document that posts fuel sales, cost of goods sold,
freight, and commission to the General Ledger.

[![Delivery Receipt flowchart: Create DR, OM freight check, Record Lifting Date auto-generating RRs, Mark As Delivered posting Sales, Inventory, Freight, and Commission GL entries, plus COS/DR price, commission, and freight sub-processes.](images/flowchart-dr.drawio.svg)](images/flowchart-dr.drawio.svg)

*Select the flowchart to open it at full size.*

## 1. Create a Delivery Receipt

You need a COS in **For DR** status with remaining volume and an active ATL with unserved volume. Open **A. Receivable
→ Delivery Receipt** and click **New**.

Fill in the form:

- **Type and Date:** Choose **Documented** or **Undocumented** and enter the DR date.
- **Manual DR#:** Enter the preprinted delivery receipt number (must be unique among active DRs).
- **Customer:** Select the customer (auto-fills address and TIN).
- **DR Details:** Add one or more detail lines pairing a **COS**, **PO**, **ATL**, and **Quantity** (cannot exceed
  remaining ATL or COS balances). One DR can consolidate multiple POs from different suppliers under the same COS and
  ATL.
- **Hauler and Transport:** Enter the **Hauler**, **Driver**, **Plate No.**, **Freight** rate, and **ECC** (extra
  charges), according to the COS delivery option.

When you click **Create**, IBS deducts the volume from the COS and ATL and compares the DR freight rate against the
COS:

- **Freight matches the COS:** Status becomes **Pending Delivery** immediately.
- **Freight differs from the COS:** Status becomes **For Approval of OM**. Delivery cannot proceed until the Operations
  Manager approves it.

## 2. Operations Manager approval (only if freight changed)

If the DR entered **For Approval of OM**, an **Operations Manager** (or Head Approver / Admin) opens the DR preview and
clicks **Approve**. Status moves to **Pending Delivery**.

## 3. Record Lifting Date (auto-creates Receiving Reports)

Once the truck lifts fuel at the depot, open the DR actions menu and click **Record Lifting Date**:

- Enter the actual **Lifting Date** (cannot fall inside a closed accounting period for non-Admin users).
- Lifting can only be recorded **once** per DR.
- IBS groups the DR's lines by **Purchase Order** and automatically creates **one already-posted Receiving Report
  (RR) per distinct PO**. A DR lifting against three POs creates three RRs, each immediately posting Inventory, Input
  VAT, AP Trade, and EWT to the General Ledger. See [Receiving Reports](../accounts-payable/receiving-reports.md).

## 4. Mark As Delivered (posts sales and cost GL)

When the customer receives the fuel, open the DR actions menu and click **Mark As Delivered**:

- Enter the **Delivered Date** (cannot be more than **2 days in the past** for non-Admin users).
- In one step, IBS:
  1. Sets DR status to **For Invoicing**.
  2. Marks the COS as fully delivered once its entire volume is delivered.
  3. Records the fuel outflow in Inventory.
  4. Posts the complete fuel-sale **General Ledger** entries—**Sales & Receivables**, **COGS & Inventory**, **Freight &
     Hauling Payable** (if applicable), and **Commission Expense & Payable** (if applicable). See
     [General Ledger (GL)](../accounting-and-reports/general-ledger.md) for the exact account entries.

From **For Invoicing**, proceed to [Sales and Service Invoices](invoices.md).

## Edits, hauler/freight changes, cancel, and void

- **Edit:** Available before delivery while the accounting period is open. Restores prior COS/ATL volumes, applies the
  updated lines, and re-runs the freight check.
- **Change Hauler / Freight:** Updates the hauler, freight rate, and freight amount. If the DR is already delivered,
  IBS posts the freight difference to the General Ledger (dated the 1st of the current open month if the delivery
  month is locked).
- **Cancel:** Stops an undelivered DR, restores COS and ATL quantities, and voids any connected posted RRs.
- **Void** (Admin only): Delivered DRs cannot be unposted. An Admin must void the DR—reversing its General Ledger
  entries (dated today), voiding its inventory and connected RRs, and restoring COS/ATL volumes.
