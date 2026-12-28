# Image and flowchart register

This book embeds the 12 AR/AP decision flowcharts alongside 1 standalone SVG diagram for Provisional Receipts banking.
All paths below are relative to `src/`.

## Draw.io workflow flowcharts (clickable full-size PNGs)

| Book file | Original figure | Chapter | Notes / v5.7.4 clarifications |
|---|---|---|---|
| `accounts-receivable/images/flowchart-cos.png` | `IBS AR-AP Flowchart-Page-1.png` | [Customer Order Slip](src/accounts-receivable/customer-order-slip.md) | COS creation, Marketing/CNC/OM/FM approvals, Appoint/Reappoint Supplier, ATL booking |
| `accounts-receivable/images/flowchart-dr.png` | `IBS AR-AP Flowchart-Page-2.png` | [Delivery Receipt](src/accounts-receivable/delivery-receipt.md) | DR creation, OM freight gate, lifting/auto-RR, delivery GL, and price/commission/freight sub-processes |
| `accounts-receivable/images/flowchart-invoicing.png` | `IBS AR-AP Flowchart-Page-2.2.png` | [Sales and Service Invoices](src/accounts-receivable/invoices.md) | Fuel Sales Invoice vs Service Invoice (including Transaction Fee DR/RR GL reversal) |
| `accounts-receivable/images/flowchart-collections.png` | `IBS AR-AP Flowchart-Page-3.png` | [Collection Receipts](src/accounts-receivable/collections.md) | Caption notes that v5.7.4 also supports **Multiple Service Invoice** collections |
| `accounts-receivable/images/flowchart-memos.png` | `IBS AR-AP Flowchart-Page-3.2.png` | [Debit and Credit Memos](src/accounts-receivable/memos.md) | Caption clarifies GL posts only upon FM Approval & Post, not before approval |
| `accounts-payable/images/flowchart-po.png` | `IBS AR-AP Flowchart-Page-4.png` | [ATL and Purchase Orders](src/accounts-payable/atl-and-purchase-orders.md) | PO creation, posting, depot transfer, Supplier SO# update, and Close PO |
| `accounts-payable/images/flowchart-po-rr.png` | `IBS AR-AP Flowchart-Page-4.2.png` | [Receiving Reports](src/accounts-payable/receiving-reports.md) | PO price update + OM approval, DR lifting auto-RR GL, RR supplier details, Close PO |
| `accounts-payable/images/flowchart-atl.png` | `IBS AR-AP Flowchart-Page-4.3.png` | [ATL and Purchase Orders](src/accounts-payable/atl-and-purchase-orders.md) | ATL volume reservation, COS ATL finalization, DR lifting link |
| `accounts-payable/images/flowchart-cv-trade.png` | `IBS AR-AP Flowchart-Page-5.png` | [Check Voucher — Trade](src/accounts-payable/check-voucher-trade.md) | Hauler, Commission, and Supplier trade payments through posting to Disbursement |
| `accounts-payable/images/flowchart-cv-nontrade.png` | `IBS AR-AP Flowchart-Page-6.png` | [Check Voucher — Non-Trade](src/accounts-payable/check-voucher-nontrade.md) | Caption clarifies Cash Advances are created directly without a prior Non-Trade Invoice |
| `accounts-payable/images/flowchart-jv.png` | `IBS AR-AP Flowchart-Page-7.png` | [Journal Vouchers](src/accounts-payable/journal-vouchers.md) | Caption notes Amortization supports `2–60` months (diagram says `3–60`) |
| `accounts-payable/images/flowchart-disbursement.png` | `IBS AR-AP Flowchart-Page-8.png` | [Treasury Disbursement](src/accounts-payable/disbursement.md) | Caption notes DCP = Cash Position and DCR = check clearing/release (`DCR ≥ DCP`) |

## Editable SVG diagram

| Book file | Chapter | Purpose |
|---|---|---|
| `accounts-receivable/images/collections-banking.svg` | [Provisional Receipts](src/accounts-receivable/provisional-receipts.md) | Pending → Posted → Deposited → Returned/Redeposit → Cleared banking cycle |

## Updating figures

Re-export any updated PNG page from `IBS AR-AP Flowchart.drawio.xml`, replace the matching file in `src/*/images/`,
and run `mdbook build` to verify rendering before pushing to `main`.
