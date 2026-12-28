# Receiving Reports

A **Receiving Report (RR)** records fuel received from a supplier against a Purchase Order, adds the fuel to inventory,
and creates the Accounts Payable liability in the General Ledger.

[![PO Price Update and Receiving Report flowchart: optional supplier price update and OM approval posting cost adjustments when posted RRs exist, DR lifting auto-posting RR GL entries, editing RR supplier details including WC#, looping until fully received, and closing the PO.](images/flowchart-po-rr.drawio.svg)](images/flowchart-po-rr.drawio.svg)

*Select the flowchart to open it at full size.*

## How Receiving Reports are created

### 1. Automatic creation from a Delivery Receipt (standard path)

In the standard fuel-trading flow, you do **not** create Receiving Reports manually. Instead, when Operations runs
**Record Lifting Date** on a [Delivery Receipt](../accounts-receivable/delivery-receipt.md):

- IBSWeb groups the DR's detail lines by **Purchase Order** and creates **one Receiving Report per distinct PO**.
- Each RR is created **already Posted** (`Status = Posted`, `RR0000000001` / `RRU000000001` series), dated on the
  **Lifting Date**, with:
  - **Due Date** = Lifting Date + PO payment terms.
  - **Truck / Vessel** defaulted to the Pickup Point depot name.
  - **Unit Cost** = `PO Final Price` (plus direct-delivery freight when applicable), rounded to 4 decimal places.
  - **Tax Percentage** copied from the supplier master file's `WithholdingTaxPercent`.
  - **Remarks** set to `"PENDING"` as a reminder that supplier billing references still need to be encoded.
- Inside the same transaction, IBSWeb:
  1. Writes the **Purchase GL entries** (`ModuleType = Purchase`, description `"Receipt of Goods"`):
     - **Dr** product **Inventory** (`101040100`–`101040500`) for net of VAT
     - **Dr** **VAT Input** (`101060200`) if the supplier is Vatable
     - **Cr** **AP Trade** (`201010100`, supplier sub-account) for net of EWT
     - **Cr** mapped **EWT Payable** (`201030250` 0.5%, `201030210` 1%, `201030220` 2%, `201030230` 5%, or `201030240`
       10%) if the supplier has Withholding Tax
  2. Adds the purchase into **Inventory** (`FilprideInventories`).
  3. Increments the PO's **Quantity Received** (marking `IsReceived = true` when fully received).
  4. Links an existing Sales Invoice to the RR when a single RR was generated for that DR.

### 2. Manual creation (exception path)

Open **A. Payable → Receiving Report → New** (`ReceivingReportCreate` policy) only when an exceptional non-DR receipt
is required directly against a posted PO:

- Manual RRs start as **Pending**, compute `GainOrLoss = QuantityReceived - QuantityDelivered` and
  `Amount = QuantityReceived × PO.FinalPrice`, and require `QuantityDelivered ≤ PO remaining quantity`.
- You must enter a **Received Date** and click **Post** (`ReceivingReportPost` policy) to write Inventory, GL, and PO
  received quantities.
- *Important caveat:* Unlike auto-generated RRs, manual RR creation does **not** automatically populate
  `TaxPercentage` from the supplier master file (it defaults to `0%`) and does not include direct-delivery freight.
  Review withholding tax carefully if you ever use the manual path.

## Record supplier details (Edit posted RR)

Auto-generated RRs are posted immediately so inventory and payables stay current, but they still lack the supplier's
paperwork.

1. Open **A. Payable → Receiving Report** and select the **Record Supplier Details** filter (also linked from the Home
   dashboard's **Logistics & Delivery Operations** section). This lists active RRs missing supplier invoice/DR/WC
   references or still showing `Cost Based on SOA = 0`.
2. Open an RR and click **Edit** (`ReceivingReportEdit` policy).
3. Enter the supplier's billing details:
   - **Supplier SI#** and **Supplier SI Date**
   - **Supplier DR#**
   - **Withdrawal Certificate (WC#)**
   - **Cost Based on SOA** (entering a non-zero value clears the RR from the pending checklist once the references are
     filled)
   - **Truck / Vessel** and **Remarks**
4. Save.

On a **Posted** RR, editing updates only these reference and metadata fields; the PO, dates, quantities, and posted GL
amounts remain locked. (On an unposted **Pending** manual RR, Edit allows changing PO, dates, and quantities.)

Finish recording supplier details before settling the RR in [Check Voucher — Trade](check-voucher-trade.md).

## Corrections: Cancel and Void

Receiving Reports have **no Unpost action**.

- **Cancel** (`ReceivingReportCancel` policy): Available for unposted `Pending` manual RRs; records canceled quantity
  and sets status to `Canceled`.
- **Void** (`Admin` only): Reverses the RR's GL entries (dated today), voids its inventory record, deducts its quantity
  back off the PO's `QuantityReceived` (clearing `IsReceived`), unlinks any Sales Invoice reference, and refreshes the
  DR's `HasReceivingReport` flag.
- **Post-lifting price changes:** If the supplier updates the unit price after the RR is posted, do **not** void the RR
  just to change cost—use **Update Price → OM Approval** on the Purchase Order instead. See
  [Authority to Load and Purchase Orders](atl-and-purchase-orders.md).
