# General Ledger and posting map

Every accounting entry in IBSWeb lives in a single General Ledger table (`FilprideGeneralLedgerBooks`). There is no
separate journal table per module—every posted operational document writes balanced debit and credit rows directly to
the General Ledger inside the same database transaction that updates the document's status.

## Anatomy of a General Ledger entry

Each General Ledger row records one debit line or one credit line:

| Field                  | Purpose                                                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------|
| **Date**               | Accounting date assigned by the posting module (delivery, lifting, posting, clearing, or service-period date) |
| **Reference**          | Source document number (`DR#`, `SV#`, `RR#`, `CR#`, `PR#`, `DM#`, `CM#`, `CV#`, `JV#`)                      |
| **AccountNo / Title**  | Fixed Chart of Accounts number and title copied at post time (renaming a COA later does not alter old rows) |
| **Debit / Credit**     | Line amount (up to 4 decimal places); every posting transaction must balance (`Sum(Debit) == Sum(Credit)`)  |
| **Description**        | Human-readable narration (for example, `"Receipt of Goods"` or `"Reversal of '...'"`)                       |
| **ModuleType**         | Source category: `Sales`, `Purchase`, `Disbursement`, `Collection`, `DebitMemo`, `CreditMemo`, or `Journal` |
| **Sub-Account**        | Optional subsidiary dimension (`Customer`, `Supplier`, `BankAccount`, or `Company`) used by Subsidiary Ledgers |
| **Counterparty**       | The other party (`Type`, `Id`, `Name`) displayed in General Ledger reports and exports                      |

## When each document writes to the General Ledger

### Accounts Receivable triggers

| Document & trigger                          | GL Date              | Debit                                         | Credit                                            | Notes / conditions                                   |
|---------------------------------------------|----------------------|-----------------------------------------------|---------------------------------------------------|------------------------------------------------------|
| **COS** (Create / Approve)                  | —                    | *(No GL written)*                             | *(No GL written)*                                 | Except `ChangePrice`/`ChangeCommission` on delivered DRs |
| **DR — Mark As Delivered** (Sale)           | `DeliveredDate`      | AR Trade (`101020100`, Customer)<br>AR CWT (`101020200`) / CWV (`101020300`) | Product Sales (`401010100`–`401010400`)<br>Output VAT (`201030100`) | AR Trade used even on COD; CWT/CWV/VAT if applicable |
| **DR — Mark As Delivered** (COGS)           | `DeliveredDate`      | Product COGS (`501010100`–`501010400`)        | Product Inventory (`101040100`–`101040400`)       | Net of VAT cost                                      |
| **DR — Mark As Delivered** (Freight / ECC)  | `DeliveredDate`      | COGS – Freight (`502010x00`)<br>Input VAT (`101060200`, if hauler vatable) | AP Hauling Payable (`201010300`, Hauler)<br>Mapped EWT (if withheld) | Only if DR carries freight or ECC          |
| **DR — Mark As Delivered** (Commission)     | `DeliveredDate`      | COGS – Commission (`503010x00`, gross)        | AP Commission Payable (`201010200`, Commissionee)<br>Mapped EWT (if withheld) | Only if COS has a commissionee             |
| **Sales Invoice — Post**                    | —                    | *(No GL written)*                             | *(No GL written)*                                 | DR already posted sales/COGS; SI marks DR `Invoiced` |
| **Service Invoice — Post** (Current/Past)   | `Period`             | AR Trade (`101020100`, Customer)<br>AR CWT / AR CWV (if applicable) | Service Current Sales (`CurrentAndPreviousNo`)<br>Output VAT (`201030100`) | WVAT at 5%, EWT per Service master |
| **Service Invoice — Post** (Future Period)  | Today + `Period`     | Today: AR Trade (+ CWT/CWV)<br>Future: Unearned Service Income | Today: Unearned Service Income + Output VAT<br>Future: Current Service Sales | Auto-defers revenue to future month |
| **Service Invoice — Transaction Fee Post**  | Last day of orig. mo | Mirror reversal of all original DR + RR rows  | Mirror reversal of all original DR + RR rows      | Followed by exempt Service Sales booking             |
| **Collection Receipt — Post**               | Posting date (today) | Cash in Bank (`101010100`, general)<br>CWT (`101060400`) / CWV (`101060600`) | AR Trade (`101020100`, Customer)<br>AR CWT / AR CWV | Blocks checks dated after current month-end          |
| **Collection Receipt — Clear**              | `ClearedDate`        | Cash in Bank (`101010100`, Bank sub-account)  | Cash in Bank (`101010100`, general)               | Moves cash to specific bank account                  |
| **Collection Receipt — Cost of Money**      | `DepositedDate`      | AP Commission Payable (`201010200`)<br>Mapped EWT (if withheld) | COGS – Commission (`503010x00`)                   | Posted under DR ref when deposited after SI due date |
| **Provisional Receipt — Post**              | Posting date (today) | Cash in Bank (`101010100`, general)<br>CWT / CWV (if any) | Category Credit Account (with tag sub-account)    | Blocks checks dated after current month-end          |
| **Provisional Receipt — Clear**             | `ClearedDate`        | Cash in Bank (`101010100`, Bank sub-account)  | Cash in Bank (`101010100`, general)               | No Cost of Money penalty                             |
| **Debit Memo — FM Approve & Post**          | `TransactionDate`    | SI: AR Trade (`101020100`) / SV: AR Non-Trade (`101020500`)<br>AR CWT / AR CWV | Product Sales or Service Sales<br>Output VAT (`201030100`) | Customer sub-account on AR line |
| **Credit Memo — FM Approve & Post**         | `TransactionDate`    | Product Sales or Service Sales<br>Output VAT (`201030100`) | SI: AR Trade (`101020100`) / SV: AR Non-Trade (`101020500`)<br>AR CWT / AR CWV | Exact mirror of Debit Memo |

### Accounts Payable and Journal triggers

| Document & trigger                          | GL Date              | Debit                                         | Credit                                            | Notes / conditions                                   |
|---------------------------------------------|----------------------|-----------------------------------------------|---------------------------------------------------|------------------------------------------------------|
| **ATL / Purchase Order — Post**             | —                    | *(No GL written)*                             | *(No GL written)*                                 | Locks PO/ATL only                                    |
| **Receiving Report — Auto-Created / Post**  | `Date` (Lifting Date)| Product Inventory (`101040100`–`101040500`)<br>Input VAT (`101060200`, if vatable) | AP Trade (`201010100`, Supplier)<br>Mapped EWT (`201030210`–`201030250`) | Auto-created already Posted on DR lifting date |
| **PO — OM Price Update Approval**           | RR/DR date or 1st of open month | Incremental Inventory + Input VAT; Incremental COGS | Incremental AP Trade + EWT; Incremental Inventory | Reversed if price dropped; logs `UnitCost` Locked Period Adjustment if locked |
| **Trade CV — Post** (Supplier/Comm./Hauler) | `Date`               | AP Trade (`201010100`) / AP Commission (`201010200`) / AP Hauling (`201010300`) | Cash in Bank (`101010100`, Bank)<br>Advances to Supplier (`101060100`, if applied) | Skips GL for `MNVP*` payees                          |
| **Non-Trade Invoice — Post** (Non-Payroll)  | `Date`               | Expense/Asset lines (net of VAT)<br>Input VAT (`101060200`) | AP Non-Trade (`201020200`, Supplier)<br>Mapped EWT (BIR) | Skips GL for `MNVP*` payees                          |
| **Non-Trade Invoice — Post** (Payroll)      | `Date`               | User-entered payroll debit lines              | User-entered payroll credit lines (incl. SSS/PHIC/HDMF/BIR) | Skips approval; starts `For Posting`           |
| **Non-Trade Payment CV — Post**             | `Date`               | AP Non-Trade / Payroll payable (Supplier)     | Cash in Bank (`101010100`, Bank)                  | Marks fully paid invoices `Paid`                     |
| **Advance CV — Employee Post**              | `Date`               | Advances to Officers & Employees (`101020400`, Employee) | Cash in Bank (`101010100`, Bank)         | Status becomes `Unliquidated`; Liquidate writes no GL |
| **Advance CV — Supplier Post**              | `Date`               | Advances to Supplier (`101060100`, Supplier)  | Cash in Bank (`101010100`, Bank)<br>Mapped EWT (trade suppliers only) | Status becomes `Posted`                      |
| **Journal Voucher — Post**                  | `Date`               | User-defined balanced debit lines             | User-defined balanced credit lines                | `AutoReverseNextMonth` reverses on Monthly Closure   |
| **Disbursement — DCP / DCR**                | —                    | *(No GL written)*                             | *(No GL written)*                                 | DCR locks CV against Unpost                          |

## How Cancel, Unpost, and Void affect the GL

- **Cancel:** Applies only to unposted drafts. Touches **no GL entries** (only reverts document status and any
  draft-stage balance allocations such as CR or CV paid amounts).
- **Unpost:** Requires an **open accounting period** for that module. **Deletes** the document's GL rows so the draft
  can be edited and re-posted cleanly. *(Not available on delivered DRs or posted RRs; blocked on CVs with a DCR date.)*
- **Void (`Admin` only):** Never deletes historical GL rows. Instead, calls `ReverseEntries` to append mirror rows
  dated **today (Philippine time)** with Debit and Credit swapped and description prefixed `"Reversal of '...'"`. Both
  the original and reversing lines remain visible for audit, netting to zero.

## What consumes the General Ledger

All financial reporting aggregates `FilprideGeneralLedgerBooks`:

- **General Ledger Book** and **General Ledger by Account Number:** Raw posted GL listings filtered by date range and
  posting status, with configured company branding.
- **Trial Balance, Profit & Loss (Level One / PNL), Balance Sheet, and Statement of Retained Earnings:** Computed from
  GL balances grouped through each account's parent hierarchy and `FinancialStatementType` (`BalanceSheet` vs `PnL`).
  The Profit & Loss Excel export shows both Month-to-Date (MTD) and Year-to-Date (YTD) amounts.
- **Monthly closure:** Validates that the month's GL balances, computes monthly **NIBIT** (net income) from PnL
  accounts, and snapshots per-account and per-sub-account period-end balances.

Because every financial report slices the same single table by date, module, and sub-account, the General Ledger remains
the single source of truth for the entire Receivable → Payable cycle.
