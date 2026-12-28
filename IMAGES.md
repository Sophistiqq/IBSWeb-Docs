# Image and flowchart register

This book embeds 12 **editable `.drawio.svg` flowcharts** (each file is both the rendered vector diagram and the
editable Draw.io source) alongside 1 standalone SVG diagram for Provisional Receipts banking. All paths below are
relative to `src/`.

## Editable Draw.io flowcharts (`.drawio.svg`)

| Book file | Chapter | Flow covered |
|---|---|---|
| `accounts-receivable/images/flowchart-cos.drawio.svg` | [Customer Order Slip](src/accounts-receivable/customer-order-slip.md) | COS creation, Marketing/CNC/OM/FM approvals, Appoint/Reappoint Supplier, ATL booking |
| `accounts-receivable/images/flowchart-dr.drawio.svg` | [Delivery Receipt](src/accounts-receivable/delivery-receipt.md) | DR creation, OM freight gate, lifting/auto-RR, delivery GL, and price/commission/freight sub-processes |
| `accounts-receivable/images/flowchart-invoicing.drawio.svg` | [Sales and Service Invoices](src/accounts-receivable/invoices.md) | Fuel Sales Invoice vs Service Invoice (including Transaction Fee DR/RR GL reversal) |
| `accounts-receivable/images/flowchart-collections.drawio.svg` | [Collection Receipts](src/accounts-receivable/collections.md) | Single/Multiple SI & SV collections, deposit/return/redeposit/clearing, and Cost of Money |
| `accounts-receivable/images/flowchart-memos.drawio.svg` | [Debit and Credit Memos](src/accounts-receivable/memos.md) | DM/CM creation, FM Approve & Post, invoice balance update, and GL posting |
| `accounts-payable/images/flowchart-po.drawio.svg` | [ATL and Purchase Orders](src/accounts-payable/atl-and-purchase-orders.md) | PO creation, posting, depot transfer, Supplier SO# update, and Close PO |
| `accounts-payable/images/flowchart-po-rr.drawio.svg` | [Receiving Reports](src/accounts-payable/receiving-reports.md) | PO price update + OM approval, DR lifting auto-RR GL, RR supplier details (incl. WC#), Close PO |
| `accounts-payable/images/flowchart-atl.drawio.svg` | [ATL and Purchase Orders](src/accounts-payable/atl-and-purchase-orders.md) | ATL volume reservation, COS finalization, OM & FM approval, and DR lifting link |
| `accounts-payable/images/flowchart-cv-trade.drawio.svg` | [Check Voucher — Trade](src/accounts-payable/check-voucher-trade.md) | Hauler, Commission, and Supplier trade payments through posting to Disbursement |
| `accounts-payable/images/flowchart-cv-nontrade.drawio.svg` | [Check Voucher — Non-Trade](src/accounts-payable/check-voucher-nontrade.md) | Non-Payroll/Payroll invoices, Payment CVs, standalone Employee/Supplier Advances, JV Liquidation & Disbursement |
| `accounts-payable/images/flowchart-jv.drawio.svg` | [Journal Vouchers](src/accounts-payable/journal-vouchers.md) | Liquidation, Accrual, Amortization (2–60 months), and Reclass JVs linked to posted CVs |
| `accounts-payable/images/flowchart-disbursement.drawio.svg` | [Treasury Disbursement](src/accounts-payable/disbursement.md) | DCP Date (Cash Position) and DCR Date (Cleared/Released, locks CV from Unpost) |

## Standalone SVG diagram

| Book file | Chapter | Purpose |
|---|---|---|
| `accounts-receivable/images/collections-banking.svg` | [Provisional Receipts](src/accounts-receivable/provisional-receipts.md) | Pending → Posted → Deposited → Returned/Redeposit → Cleared banking cycle |

## Editing a flowchart

Open any `.drawio.svg` file directly in **Draw.io Desktop** (or VS Code's **Draw.io Integration** extension,
`hediet.vscode-drawio`), edit the diagram, and press **Save** (`Ctrl+S`)—the rendered SVG and embedded Draw.io XML
update in one file. Commit and push to `main` to publish automatically.
