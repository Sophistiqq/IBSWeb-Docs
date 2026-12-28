# Chart of Accounts

This reference lists the core **Chart of Accounts** numbers and official titles automatically used by **IBS** across
the Accounts Receivable, Accounts Payable, Inventory, Payroll, and Treasury workflows.

## Assets

| Account No. | Account Title | Normal Balance | Primary Use in IBS |
|---|---|---|---|
| `101010100` | Cash in Bank | Debit | Customer collections, bank clearing transfers, and check disbursements |
| `101020100` | AR-Trade Receivable | Debit | Fuel deliveries (DR), Service Invoices, Sales Invoice DM/CM, and Collections |
| `101020200` | AR-Trade - CWT | Debit | Customer Expanded Withholding Tax receivable (cleared on Collection Receipt) |
| `101020300` | AR-Trade - CWVAT | Debit | Customer Withholding VAT receivable (cleared on Collection Receipt) |
| `101020400` | Advances to Employees | Debit | Employee Cash Advance CVs (settled via Liquidation Journal Voucher) |
| `101020500` | AR-Non Trade Receivable | Debit | Debit Memos and Credit Memos against Service Invoices |
| `101040100` | Inventory - Biodiesel | Debit | Biodiesel fuel receipts (RR) and delivery outflows (DR) |
| `101040200` | Inventory - Econogas | Debit | Econogas fuel receipts (RR) and delivery outflows (DR) |
| `101040300` | Inventory - Envirogas | Debit | Envirogas fuel receipts (RR) and delivery outflows (DR) |
| `101040400` | Inventory - Diesel | Debit | Diesel fuel receipts (RR) and delivery outflows (DR) |
| `101040500` | Inventory - CME | Debit | CME receipts (RR) |
| `101060100` | Advances to Suppliers | Debit | Supplier Advance CVs (applied against Trade Supplier Check Vouchers) |
| `101060200` | Vat - Input | Debit | Vatable purchases (RR), hauler freight (DR), and Non-Trade Invoices |
| `101060400` | Creditable Withholding Tax | Debit | Customer EWT certificates (BIR Form 2307) recorded on CR and PR posting |
| `101060600` | Creditable Withholding Vat - Input | Debit | Customer WVAT certificates (BIR Form 2306) recorded on CR and PR posting |

## Liabilities

| Account No. | Account Title | Normal Balance | Primary Use in IBS |
|---|---|---|---|
| `201010100` | Accounts Payables - Trade | Credit | Fuel supplier payables created on RR and settled by Trade Supplier CV |
| `201010200` | AP - Commission Payable | Credit | Dealer/agent commissions created on DR, settled by Commission CV, or reduced by Cost of Money |
| `201010300` | AP - Hauling Payable | Credit | Hauler freight created on DR and settled by Hauler CV |
| `201020200` | AP - Accounts Payables - Non - Trade | Credit | Operating expense payables created on Non-Trade Invoices and settled by Payment CV |
| `201030100` | Vat - Output | Credit | Output VAT on vatable fuel deliveries (DR), Service Invoices, and Sales DM/CM |
| `201030250` | Expanded Withholding Tax .5% | Credit | 0.5% EWT payable |
| `201030210` | Expanded Withholding Tax 1% | Credit | 1% EWT payable (e.g., trade goods) |
| `201030220` | Expanded Withholding Tax 2% | Credit | 2% EWT payable (e.g., services / hauling) |
| `201030230` | Expanded Withholding Tax 5% | Credit | 5% EWT payable (e.g., rent / services) |
| `201030240` | Expanded Withholding Tax 10% | Credit | 10% EWT payable (e.g., commissions / professional fees) |
| `201030300` | Witholding Tax On Wages | Credit | Payroll withholding tax remittance |
| `201030520` | HDMF Contribution Payable | Credit | Pag-IBIG payroll remittance |
| `201030530` | PHIC Contribution Payable | Credit | PhilHealth payroll remittance |
| `201030540` | SSS Contribution Payable | Credit | SSS payroll remittance |

## Revenue

| Account No. | Account Title | Normal Balance | Primary Use in IBS |
|---|---|---|---|
| `401010100` | Sales - Biodiesel | Credit | Biodiesel deliveries (DR) and Sales Invoice DM/CM |
| `401010200` | Sales - Econogas | Credit | Econogas deliveries (DR) and Sales Invoice DM/CM |
| `401010300` | Sales - Envirogas | Credit | Envirogas deliveries (DR) and Sales Invoice DM/CM |
| `401010400` | Sales - Diesel | Credit | Diesel deliveries (DR) and Sales Invoice DM/CM |

*(Service Invoice revenue and unearned service income accounts are configured per Service item in the Service master file; Provisional Receipt credit accounts are configured per Collection Category.)*

## Cost of Goods Sold (COGS)

| Account No. | Account Title | Normal Balance | Primary Use in IBS |
|---|---|---|---|
| `501010100` | COGS - Biodiesel | Debit | Cost of Biodiesel delivered (DR) and PO price adjustments |
| `501010200` | COGS - Econogas | Debit | Cost of Econogas delivered (DR) and PO price adjustments |
| `501010300` | COGS - Envirogas | Debit | Cost of Envirogas delivered (DR) and PO price adjustments |
| `501010400` | COGS - Diesel | Debit | Cost of Diesel delivered (DR) and PO price adjustments |
| `502010100` | COGS - Freight - Biodiesel | Debit | Hauler freight & ECC on Biodiesel deliveries |
| `502010200` | COGS - Freight - Econogas | Debit | Hauler freight & ECC on Econogas deliveries |
| `502010300` | COGS - Freight - Envirogas | Debit | Hauler freight & ECC on Envirogas deliveries |
| `502010400` | COGS - Freight - Diesel | Debit | Hauler freight & ECC on Diesel deliveries |
| `503010100` | COGS - Commission - Biodiesel | Debit | Sales commission on Biodiesel deliveries (offset by Cost of Money) |
| `503010200` | COGS - Commission - Econogas | Debit | Sales commission on Econogas deliveries (offset by Cost of Money) |
| `503010300` | COGS - Commission - Envirogas | Debit | Sales commission on Envirogas deliveries (offset by Cost of Money) |
| `503010400` | COGS - Commission - Diesel | Debit | Sales commission on Diesel deliveries (offset by Cost of Money) |
