# Provisional Receipts

A **Provisional Receipt (PR)** records a non-trade or miscellaneous collection that does not settle a Sales Invoice or
Service Invoice through the Collection Receipt flow—such as intercompany reimbursements, employee repayments, or bank
transfers categorized by accounting.

![Collection and Provisional Receipt banking flow: Create Receipt (Pending), Post Receipt (Posted), Add Deposit Info (Deposited), and Apply Clearing Date (Cleared), with a Returned Check branch requiring Redeposit before clearing.](images/collections-banking.svg)

## Prerequisites: Collection Categories

Every Provisional Receipt must choose an active **Collection Category**, configured by an Administrator under **Master
File → Collection Categories**. Each category controls:

- **Credit Account:** The leaf Chart of Accounts entry credited when the PR is posted.
- **Tagging Requirement:** Whether a sub-account tag is `None`, `Optional`, or `Required`.
- **Allowed Tag Types:** Which master-file entities may be tagged—**Company**, **Employee** (from Supplier records
  with category `Employee`), and/or **Bank Account**.

Once any PR references a Collection Category, Administrators can only toggle its active status; its credit account and
tagging rules are locked to protect audit consistency.

## 1. Create a Provisional Receipt

Open **A. Receivable → Provisional Receipt** and click **New Receipt** (`ProvisionalReceiptCreate` policy).

1. Select the **Document Type** (`Undocumented` by default → `PRU000000001`; or `Documented` → `PR0000000001`).
2. Select the **Collection Category**.
3. Complete the **Tagging** section if allowed or required by the category:
   - Selecting a **Company** or **Employee** automatically fills the **Payer Name** and **Payer Address** from the
     master file.
   - Selecting a **Bank Account** tag—or leaving the receipt untagged—requires manually entering **Received From (Payer
     Name)** (up to 200 characters).
4. Enter the **Transaction Date**, **Reference#**, remarks, and payment amounts (**Cash**, **Check**, **Manager's
   Check**, **EWT**, and/or **WVAT**; total must be greater than `0`, non-negative, up to 4 decimal places).
5. Click **Create**. The PR is saved as **Pending**.

Only **Pending** PRs in an open `ProvisionalReceipt` period can be edited (`ProvisionalReceiptEdit` policy).

## 2. Post the Provisional Receipt

Open the PR's **Print** page and click **Post** (`ProvisionalReceiptPost` policy).

Like Collection Receipts, posting is blocked if:

- The PR's transaction date falls in a locked `ProvisionalReceipt` period, or
- A **Check Date** is later than the **last day of the current month**.

When posted, status becomes **Posted** and IBSWeb writes General Ledger entries **dated on the posting date (today)**
(`ModuleType = Collection`):

- **Dr** Cash in Bank (`101010100`, general) for Cash + Check + Manager's Check
- **Dr** Creditable Withholding Tax (`101060400`) for EWT, if any
- **Dr** Creditable Withholding VAT (`101060600`) for WVAT, if any
- **Cr** the Collection Category's configured **Credit Account** for the full total, tagged with the resolved
  Company, Employee (Supplier), or Bank Account sub-account (if any)

## 3. Deposit, return, redeposit, and clear

Provisional Receipts follow the exact same banking lifecycle as Collection Receipts:

1. **Add Deposit Info** (`ProvisionalReceiptAddDepositInfo`): Pick an active bank account and deposit date →
   **Deposited**.
2. **Apply Clearing Date** (`ProvisionalReceiptApplyClearingDate`): Enter the clearing date → **Cleared**. IBSWeb posts
   a bank-transfer GL entry dated on `ClearedDate` (Dr Cash in Bank `101010100` with the deposit Bank Account
   sub-account / Cr Cash in Bank `101010100` general). There is no Cost of Money penalty on Provisional Receipts.
3. **Bounced checks:** Use **Return Check** (`ProvisionalReceiptReturnCheck`) → **Returned**, then **Redeposit**
   (`ProvisionalReceiptRedeposit`) → **Redeposited** before clearing.

*Link to employee liquidations:* A non-canceled, non-voided Provisional Receipt tagged to an **Employee** can be
referenced on a **Liquidation Journal Voucher** for that employee. See
[Journal Vouchers](../accounts-payable/journal-vouchers.md).

## Corrections: Cancel, Unpost, and Void

- **Cancel** (`ProvisionalReceiptCancel`): Cancels a `Pending` PR.
- **Unpost** (`ProvisionalReceiptUnpost`): Requires an open `ProvisionalReceipt` period; deletes the PR's GL entries
  and returns status to `Pending`. *(Like CR, avoid unposting already-deposited or cleared PRs because banking dates
  are not cleared by Unpost.)*
- **Void** (`Admin` only): Allowed on active posted states (`Posted`, `Deposited`, `Returned`, `Redeposited`,
  `Cleared`); inserts mirror reversal GL entries dated today and sets status to `Voided`.
