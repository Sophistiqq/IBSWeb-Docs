# General Ledger (GL)

Every accounting entry in **IBS** lives in a single General Ledger. There is no separate journal per module—each posted
operational document writes balanced debit and credit lines directly to the General Ledger inside the same step that
posts the document.

## Anatomy of a General Ledger entry

| Field | Purpose |
|---|---|
| **Date** | Accounting date assigned by the source module (delivery, lifting, posting, clearing, or service-period date) |
| **Reference** | Source document number (DR#, SV#, RR#, CR#, PR#, DM#, CM#, CV#, or JV#) grouping all lines of one transaction |
| **Account No. & Title** | Chart of Accounts number and title copied at posting time (renaming an account later does not alter historical rows) |
| **Debit / Credit** | Amount (up to 4 decimal places); total debits must equal total credits or posting fails |
| **Description** | Human-readable narration (for example, *"Receipt of Goods"* or *"Reversal of '...'"*) |
| **Module** | Source category (Sales, Purchase, Disbursement, Collection, Debit Memo, Credit Memo, or Journal) |
| **Sub-Account** | Optional Customer, Supplier, Bank Account, or Company dimension powering Subsidiary Ledgers |
| **Counterparty** | The other party displayed on General Ledger reports and exports |

See [Chart of Accounts](chart-of-accounts.md) for the complete list of account numbers and official titles used below.

## When each document posts to the General Ledger

### Accounts Receivable triggers

| Document & Event | GL Date | Debit | Credit | Conditions / Notes |
|---|---|---|---|---|
| **COS**<br>Create / Approve | — | *(No GL written)* | *(No GL written)* | Price or commission changes adjust delivered DRs |
| **Delivery Receipt**<br>Mark As Delivered (Sale) | Delivery Date | `101020100` AR-Trade Receivable<br>`101020200` AR-Trade - CWT<br>`101020300` AR-Trade - CWVAT | `401010100–401010400` Sales (by product)<br>`201030100` Vat - Output | Customer sub-account on AR (including COD); CWT, CWVAT, and VAT if applicable |
| **Delivery Receipt**<br>Mark As Delivered (COGS) | Delivery Date | `501010100–501010400` COGS (by product) | `101040100–101040400` Inventory (by product) | Net of VAT cost |
| **Delivery Receipt**<br>Mark As Delivered (Freight / ECC) | Delivery Date | `502010100–502010400` COGS - Freight<br>`101060200` Vat - Input | `201010300` AP - Hauling Payable<br>`201030210–201030250` EWT Payable | Only if DR carries freight or ECC; Input VAT if hauler is vatable; EWT if withheld |
| **Delivery Receipt**<br>Mark As Delivered (Commission) | Delivery Date | `503010100–503010400` COGS - Commission | `201010200` AP - Commission Payable<br>`201030210–201030250` EWT Payable | Only if COS has a commissionee; EWT if withheld |
| **Sales Invoice**<br>Post | — | *(No GL written)* | *(No GL written)* | DR already posted sales and cost; SI marks the DR Invoiced |
| **Service Invoice**<br>Post (Current / Past Period) | Service Period | `101020100` AR-Trade Receivable<br>`101020200` AR-Trade - CWT<br>`101020300` AR-Trade - CWVAT | Service Current Revenue account<br>`201030100` Vat - Output | Customer sub-account on AR; VAT, EWT, and 5% WVAT if applicable |
| **Service Invoice**<br>Post (Future Period) | Posting Date<br>↓<br>Future Period | **Today:** AR-Trade (+ CWT / CWVAT)<br>↓<br>**Future:** Unearned Service Income | **Today:** Unearned Service Income + Output VAT<br>↓<br>**Future:** Current Service Revenue | Automatically defers income until the future service period |
| **Service Invoice**<br>Transaction Fee — Post | Month-end of orig. entries | Mirror reversal of all original DR + RR rows | Mirror reversal of all original DR + RR rows | Followed by exempt Service Revenue entry |
| **Collection Receipt**<br>Post | Posting Date | `101010100` Cash in Bank (general)<br>`101060400` Creditable Withholding Tax<br>`101060600` Creditable Withholding Vat - Input | `101020100` AR-Trade Receivable<br>`101020200` AR-Trade - CWT<br>`101020300` AR-Trade - CWVAT | Blocks checks dated after the current month |
| **Collection Receipt**<br>Apply Clearing Date | Clearing Date | `101010100` Cash in Bank (deposit bank) | `101010100` Cash in Bank (general) | Reclassifies cash onto the deposit bank account |
| **Collection Receipt**<br>Cost of Money (late deposit) | Deposit Date | `201010200` AP - Commission Payable<br>`201030210–201030250` EWT Payable | `503010100–503010400` COGS - Commission | Only on Sales Invoices deposited after due date with commission |
| **Provisional Receipt**<br>Post | Posting Date | `101010100` Cash in Bank (general)<br>`101060400` CWT / `101060600` CWVAT | Category Credit Account | Tagged to Company, Employee, or Bank Account per category |
| **Provisional Receipt**<br>Apply Clearing Date | Clearing Date | `101010100` Cash in Bank (deposit bank) | `101010100` Cash in Bank (general) | Moves cash to the deposit bank account |
| **Debit Memo**<br>FM Approve & Post | Transaction Date | SI: `101020100` AR-Trade Receivable<br>SV: `101020500` AR-Non Trade Receivable<br>`101020200` CWT / `101020300` CWVAT | `401010100–401010400` Sales or Service Revenue<br>`201030100` Vat - Output | Increases customer receivable |
| **Credit Memo**<br>FM Approve & Post | Transaction Date | `401010100–401010400` Sales or Service Revenue<br>`201030100` Vat - Output | SI: `101020100` AR-Trade Receivable<br>SV: `101020500` AR-Non Trade Receivable<br>`101020200` CWT / `101020300` CWVAT | Exact mirror of Debit Memo; reduces customer receivable |

### Accounts Payable and Journal triggers

| Document & Event | GL Date | Debit | Credit | Conditions / Notes |
|---|---|---|---|---|
| **ATL / Purchase Order**<br>Post | — | *(No GL written)* | *(No GL written)* | Locks the PO/ATL only |
| **Receiving Report**<br>Auto-Created / Post | Lifting Date | `101040100–101040500` Inventory<br>`101060200` Vat - Input | `201010100` Accounts Payables - Trade<br>`201030210–201030250` EWT Payable | Auto-created already Posted on DR lifting date |
| **Purchase Order**<br>OM Price Approval | RR/DR Date (or 1st of open month) | Incremental Inventory + Input VAT<br>Incremental COGS | Incremental AP-Trade + EWT<br>Incremental Inventory | Reversed if price drops; applies to already-posted RRs |
| **Trade Check Voucher**<br>Post (Supplier / Comm. / Hauler) | CV Date | `201010100` AP-Trade<br>`201010200` AP-Commission Payable<br>`201010300` AP-Hauling Payable | `101010100` Cash in Bank (deposit bank)<br>`101060100` Advances to Suppliers (if applied) | Supplier, commissionee, or hauler sub-account |
| **Non-Trade Invoice**<br>Post (Non-Payroll) | Invoice Date | Expense / Asset accounts (net of VAT)<br>`101060200` Vat - Input | `201020200` AP - Non-Trade<br>`201030210–201030240` EWT Payable | Supplier sub-account on AP; BIR on EWT |
| **Non-Trade Invoice**<br>Post (Payroll) | Invoice Date | Payroll expense debit lines | Payroll & government remittance payables (`201030300`, `201030520–201030540`) | Skips approval; starts For Posting |
| **Non-Trade Payment CV**<br>Post | Payment Date | `201020200` AP - Non-Trade (or Payroll payable) | `101010100` Cash in Bank (bank account) | Marks fully settled invoices Paid |
| **Advance CV — Employee**<br>Post | Payment Date | `101020400` Advances to Employees | `101010100` Cash in Bank (bank account) | Status becomes Unliquidated; Liquidate writes no GL |
| **Advance CV — Supplier**<br>Post | Payment Date | `101060100` Advances to Suppliers | `101010100` Cash in Bank (bank account)<br>`201030210–201030250` EWT (Trade suppliers only) | Status becomes Posted |
| **Journal Voucher**<br>Post | JV Date | User-defined debit lines | User-defined credit lines | Must balance; flagged accruals auto-reverse on Monthly Closure |
| **Disbursement**<br>DCP / DCR Dates | — | *(No GL written)* | *(No GL written)* | DCR locks the CV against Unpost |

## Corrections and reversals

- **Cancel:** Stops an unposted draft. Writes **no GL rows** (only reverts draft status and draft balance allocations).
- **Unpost:** Requires an **open accounting period**. Removes the document's GL entries so it can be edited and
  re-posted cleanly.
- **Void** (Admin only): Never deletes historical GL rows. Inserts mirror reversal rows dated **today** with Debit and
  Credit swapped (*"Reversal of '...'"*) so both original and reversing lines remain visible and net to zero.

## What consumes the General Ledger

All financial reporting aggregates this single General Ledger:

- **General Ledger Book** and **General Ledger by Account Number:** Raw posted listings filtered by date range and
  posting status, headed with company branding.
- **Trial Balance, Profit & Loss (Level One / PNL), Balance Sheet, and Statement of Retained Earnings:** Computed from
  GL balances grouped through each account's parent hierarchy (Balance Sheet vs. Profit & Loss). The Profit & Loss
  Excel export displays both Month-to-Date (MTD) and Year-to-Date (YTD) figures.
- **Monthly Closure:** Validates that the month's books balance, computes monthly net income (NIBIT), and snapshots
  period-end account and sub-account balances.
