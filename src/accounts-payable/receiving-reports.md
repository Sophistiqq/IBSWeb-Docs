# Receiving Reports

A **Receiving Report (RR)** records fuel received from a supplier against a Purchase Order, adds the fuel to inventory,
and creates the Accounts Payable liability in the General Ledger.

[![PO Price Update and Receiving Report flowchart: optional supplier price update and OM approval posting cost adjustments when posted RRs exist, DR lifting auto-posting RR GL entries, editing RR supplier details including WC#, looping until fully received, and closing the PO.](images/flowchart-po-rr.drawio.svg)](images/flowchart-po-rr.drawio.svg)

*Select the flowchart to open it at full size.*

## How Receiving Reports are created

### 1. Automatic creation from a Delivery Receipt (standard path)

In the standard fuel-trading flow, Receiving Reports are created automatically when Operations runs **Record Lifting
Date** on a [Delivery Receipt](../accounts-receivable/delivery-receipt.md):

- IBS groups the DR's lines by **Purchase Order** and creates **one Receiving Report per distinct PO**.
- Each RR is created **already Posted**, dated on the **Lifting Date**, with its due date computed from PO payment
  terms, depot set as truck/vessel, unit cost taken from the PO final price (plus direct-delivery freight where
  applicable), and remarks flagged as **PENDING** until supplier references are encoded.
- Immediately upon creation, IBS adds the fuel to Inventory, updates the PO's received quantity, and posts **Inventory,
  Input VAT, AP Trade, and EWT** to the [General Ledger](../accounting-and-reports/general-ledger.md).

### 2. Manual creation (exception path)

Open **A. Payable → Receiving Report → New** only when an exceptional non-DR receipt is needed directly against a
posted PO. Manual RRs start as **Pending**, require entering a received date and clicking **Post**, and do not
automatically inherit supplier withholding tax rates or direct-delivery freight—verify tax settings carefully when
using this path.

## Record supplier details (Edit posted RR)

Auto-generated RRs are posted immediately so inventory and payables stay current, then updated once supplier paperwork
arrives:

1. Open **A. Payable → Receiving Report** and filter by **Record Supplier Details** (lists active RRs still missing
   supplier billing references or SOA cost).
2. Open an RR and click **Edit**.
3. Enter the supplier's billing details:
   - **Supplier SI#** and **Supplier SI Date**
   - **Supplier DR#**
   - **Withdrawal Certificate (WC#)**
   - **Cost Based on SOA**
   - **Truck / Vessel** and **Remarks**
4. Save.

On a **Posted** RR, editing updates only these supplier reference fields—PO, dates, quantities, and posted GL amounts
remain locked. Complete supplier details before settling the RR in [Check Voucher — Trade](check-voucher-trade.md).

## Corrections: Cancel and Void

Posted Receiving Reports cannot be unposted.

- **Cancel:** Cancels an unposted **Pending** manual RR.
- **Void** (Admin only): Reverses the RR's GL entries (dated today), voids its inventory record, restores the PO's
  unreceived balance, and clears any linked Sales Invoice/DR receiving flag.
- **Post-lifting price changes:** Do not void an RR just to adjust cost—use **Update Price → OM Approval** on the
  [Purchase Order](atl-and-purchase-orders.md) instead.
