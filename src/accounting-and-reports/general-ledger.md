# General Ledger (GL)

Every accounting entry in **IBS** lives in a single General Ledger. There is no separate journal per module—each posted
operational document writes balanced debit and credit lines directly to the General Ledger in the same step that posts
the document.

## Anatomy of a General Ledger entry

| Field | Purpose |
|---|---|
| **Date** | Accounting date assigned by the module (delivery, lifting, posting, clearing, or service-period date) |
| **Reference** | Source document number (DR#, SV#, RR#, CR#, PR#, DM#, CM#, CV#, or JV#) grouping all lines of one document |
| **Account No. & Title** | Chart of Accounts account number and title copied at posting time |
| **Debit / Credit** | Line amounts (up to 4 decimal places); exactly one side is non-zero per line |
| **Description** | Human-readable narration (for example, *"Receipt of Goods"* or *"Collection of Receivable"*) |
| **Module** | Which module created the entry (Sales, Purchase, Disbursement, Collection, Debit Memo, Credit Memo, or Journal) |
| **Sub-Account** | Optional Customer, Supplier, Bank Account, or Company tag powering Subsidiary Ledger reports |
| **Counterparty** | The other party associated with the entry, shown on General Ledger reports and exports |

## How entries get written

When a document is posted, IBS:

1. Looks up the official account titles from the **Chart of Accounts** master file using their fixed account numbers
   (such as `101010100` Cash in Bank, `101020100` AR–Trade, `201010100` AP–Trade, and `101060200` Input VAT).
2. Creates one General Ledger row per debit line and one row per credit line.
3. Runs a **balance check**—total debits must equal total credits, otherwise posting is rejected.
4. Saves all GL lines together with the document status change in one transaction.

*Important:* Because both the account number and account title are copied onto each GL line at posting time, renaming
an account in the Chart of Accounts later does not change already-posted entries.

## When each document fills the GL — the trigger map

*(Note: **Customer Order Slips**, **Sales Invoices**, **Authority to Load**, **Purchase Order posting**, and
**Disbursement DCP/DCR dates** write no General Ledger entries on their own. Fuel sales and costs are booked on the
Delivery Receipt and Receiving Report.)*

### Delivery Receipt

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **Sale booked**<br>(at Mark As Delivered) | AR–Trade | | *including cash-on-delivery sales; tagged to the customer* |
| | AR–CWT | | *only if EWT withheld* |
| | AR–CWV | | *only if WVAT withheld* |
| | | Sales – [Product] | |
| | | Output VAT | *only if vatable* |
| **COGS booked**<br>(at Mark As Delivered) | COGS – [Product] | | |
| | | Inventory – [Product] | |
| **Freight Cost booked**<br>(at Mark As Delivered) | COGS – Freight – [Product] | | *only if DR carries freight or ECC* |
| | VAT–Input | | *only if hauler is vatable* |
| | | AP – Hauling Payable | *tagged to the hauler* |
| | | EWT Payable | *only if hauler is withheld* |
| **Commission booked**<br>(at Mark As Delivered) | COGS – Commission – [Product] | | *only if COS has a commissionee* |
| | | AP – Commission Payable | *tagged to the commissionee* |
| | | EWT Payable | *only if commissionee is withheld* |

### Service Invoice

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **Service Invoice (Transaction Fee) — Post** | Reversal of every original DR + RR line (Dr ↔ Cr swapped) | | *dated month-end of each original entry* |
| **Service Invoice — Post** | AR–Trade | | *tagged to the customer* |
| | AR–CWT | | *only if EWT withheld* |
| | AR–CWV | | *only if WVAT withheld* |
| | | Current Service Sales | *service period is current or earlier* |
| | | Unearned Service Income | *service period is in the future* |
| | | Output VAT | *only if vatable* |
| **Future period transfer** | Unearned Service Income | Current Service Sales | *dated in the future service period* |

### Collection Receipt

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **Post CR** | Cash in Bank (general) | | *cash + check + manager's check* |
| | CWT | | *only if EWT withheld* |
| | CWV | | *only if WVAT withheld* |
| | | AR–Trade | *tagged to the customer* |
| | | AR–CWT | *only if EWT withheld* |
| | | AR–CWV | *only if WVAT withheld* |
| **Apply Clearing Date** | Cash in Bank (deposit bank) | | *dated on clearing date* |
| | | Cash in Bank (general) | |
| **Apply Clearing Date — Cost of Money** | AP – Commission Payable | | *only on Sales Invoices deposited after due date AND DR has commission* |
| | EWT Payable | | *only if commissionee is withheld* |
| | | COGS – Commission | |

### Provisional Receipt

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **Post PR** | Cash in Bank (general) | | *cash + check + manager's check* |
| | CWT | | *only if EWT withheld* |
| | CWV | | *only if WVAT withheld* |
| | | Category Credit Account | *per selected Collection Category & tag* |
| **Apply Clearing Date** | Cash in Bank (deposit bank) | | *dated on clearing date* |
| | | Cash in Bank (general) | |

### Debit Memo / Credit Memo

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **Debit Memo — FM Approve & Post** | AR–Trade *(Sales Invoice)*<br>AR–Non-Trade *(Service Invoice)* | | *net of EWT/WVAT; tagged to the customer* |
| | AR–CWT | | *only if EWT* |
| | AR–CWV | | *only if WVAT* |
| | | Sales / Service Sales | |
| | | Output VAT | *only if vatable* |
| **Credit Memo — FM Approve & Post** | Sales / Service Sales | | *exact mirror of Debit Memo* |
| | Output VAT | | *only if vatable* |
| | | AR–Trade *(Sales Invoice)*<br>AR–Non-Trade *(Service Invoice)* | *net of EWT/WVAT; tagged to the customer* |
| | | AR–CWT | *only if EWT* |
| | | AR–CWV | *only if WVAT* |

### ATL / Purchase Order / Receiving Report

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **RR auto-created from DR lifting date**<br>*(already Posted)* | Inventory – [Product] | | *net of VAT* |
| | Input VAT | | *only if supplier is vatable* |
| | | AP – Trade | *tagged to the supplier* |
| | | EWT Payable | *mapped by supplier's tax %* |
| **PO — OM Price Approval** | Cost adjustment on posted RRs (Inventory, Input VAT, COGS) | AP – Trade, EWT Payable, Inventory | *reversed if price dropped; dated 1st of open month if period is locked* |

### Check Voucher — Trade

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **Post CV**<br>*(Supplier / Commission / Hauler)* | AP – Trade *(Supplier)*<br>AP – Commission Payable *(Commission)*<br>AP – Hauling Payable *(Hauler)* | | *depends on payment type; tagged to payee* |
| | | Cash in Bank (bank account) | *check amount* |
| | | Advances to Suppliers | *only if a supplier advance is applied* |

### Check Voucher — Non-Trade (Invoice / Payment / Advance)

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **Non-Trade Invoice — Post** | Expense / Asset lines | | *net of VAT* |
| | VAT–Input | | *if applicable* |
| | | AP – Non-Trade | *tagged to the supplier* |
| | | EWT Payable | *if applicable; tagged to BIR* |
| **Payroll Invoice — Post** | Payroll expense lines | | *user-entered payroll entries* |
| | | Payroll & government payables | *SSS, PhilHealth, Pag-IBIG, BIR, AP Non-Trade* |
| **Payment CV — Post** | AP – Non-Trade / Payroll Payable | | *settles posted invoices* |
| | | Cash in Bank (bank account) | |
| **Advance CV — Employee Post** | Advances to Employees | | *status becomes Unliquidated; Liquidate writes no GL* |
| | | Cash in Bank (bank account) | |
| **Advance CV — Supplier Post** | Advances to Suppliers | | *gross advance amount* |
| | | EWT Payable | *only for Trade suppliers (not Non-Trade)* |
| | | Cash in Bank (bank account) | *net check amount* |

### Journal Voucher

| GL Event / Trigger | Debit | Credit | Conditions |
|---|---|---|---|
| **Post JV** | User-defined debit lines | User-defined credit lines | *must balance; flagged accruals auto-reverse on Monthly Closure* |

## Corrections and reversals

- **Cancel:** Touches **no GL rows**—only reverts draft status and draft balance allocations.
- **Unpost:** Requires an **open accounting period**. Removes the document's GL rows so re-posting writes them fresh.
- **Void** (Admin only): Never deletes historical GL rows. Inserts mirror reversal rows dated **today** with Debit and
  Credit swapped (*"Reversal of '...'"*) so both sides remain visible and net to zero.

## What consumes the General Ledger

All financial reporting aggregates this single General Ledger:

- **General Ledger Book** and **General Ledger by Account Number:** Raw posted listings filtered by date range and
  posting status, headed with company branding.
- **Trial Balance, Profit & Loss (Level One / PNL), Balance Sheet, and Statement of Retained Earnings:** Computed from
  GL balances grouped through each account's parent hierarchy (Balance Sheet vs. Profit & Loss). The Profit & Loss
  Excel report shows both Month-to-Date (MTD) and Year-to-Date (YTD) amounts.
- **Monthly Closure:** Validates that the month's books balance, computes monthly net income (NIBIT), and snapshots
  period-end account and sub-account balances.
