# Debit and Credit Memos

Use a **Debit Memo (DM)** or **Credit Memo (CM)** to adjust a posted Sales Invoice or Service Invoice without issuing a
replacement invoice:

- **Debit Memo (DM):** The customer owes **more** (for example, an upward price adjustment or underbilling). Posting
  **increases** the invoice balance.
- **Credit Memo (CM):** The customer owes **less** (for example, a downward price adjustment, allowance, or return).
  Posting **decreases** the invoice balance.

[![Debit Memo and Credit Memo flowchart: choose Debit Memo (increases balance) or Credit Memo (decreases balance), then route to Finance Manager approval and posting.](images/flowchart-memos.png)](images/flowchart-memos.png)

*Select the flowchart to open it at full size. Note: GL entries are written when the Finance Manager approves and posts the memo, not before approval.*

## 1. Create a Debit Memo or Credit Memo

Open **A. Receivable → Debit Memo** (or **Credit Memo**) and click **New** (`DebitMemoCreate` or `CreditMemoCreate`
policy).

Choose the invoice source:

- **Sales Invoice:** Select the posted Sales Invoice, then enter **Quantity** and **Adjusted Price (SRP/Adjustment)**.
  IBSWeb computes the memo amount as `Quantity × Adjusted Price` and inherits the invoice's Documented/Undocumented
  series (`DM` / `DMU` or `CM` / `CMU`).
- **Service Invoice:** Select the posted Service Invoice, then enter the billing **Period (`YYYY-MM`)** and **Amount**.

Enter the required **Description** and optional **Remarks**, then click **Create**.

### Key creation rules

- **One pending memo per invoice:** IBSWeb blocks creating a new Debit Memo or Credit Memo if the same Sales Invoice or
  Service Invoice already has **any** active DM or CM awaiting approval or posting (`For Approval of FM` or
  `For Posting`). Post, cancel, or void the earlier memo before creating another.
- **Initial status:** Every new DM or CM starts in **For Approval of FM**.
- **Sign convention:** Debit Memos store positive amounts; Credit Memos store negative amounts internally so net AR
  calculations reconcile automatically.

## 2. Finance Manager approval and posting (one step)

Open the memo's **Print** page. An authorized approver (**`FinanceManager`** or **`Admin`**—note that `HeadApprover`
is not included on this action) clicks **Approve & Post**.

In one transaction, IBSWeb:

1. Records the approver and approval date, posts the memo, and sets status directly to **Posted** (passing through
   `For Posting` automatically; a standalone **Post** action remains available if a legacy memo sits in `For Posting`).
2. **Adjusts the linked invoice balance immediately:**
   - Debit Memo adds to the invoice's balance; Credit Memo subtracts from it.
   - Recalculates the invoice's CWT and CWV tax balances.
   - For **Service Invoices**, also refreshes `IsPaid` and `PaymentStatus` (`OverPaid`, `Paid`, or `Pending`). *(For
     Sales Invoices, payment status is not recalculated by DM/CM.)*
3. **Posts General Ledger entries** dated on the memo's `TransactionDate` (`ModuleType = DebitMemo` or `CreditMemo`):
   - **Sales Invoice DM:** Dr AR Trade (`101020100`, customer sub-account), Dr AR CWT (`101020200`) / AR CWV
     (`101020300`) if applicable; Cr product **Sales** (`401010x00`) and Output VAT (`201030100`) if vatable.
   - **Service Invoice DM:** Dr **AR Non-Trade (`101020500`, customer sub-account)**, Dr AR CWT / AR CWV if applicable;
     Cr the Service's `CurrentAndPreviousNo` account and Output VAT (`201030100`) if vatable.
   - **Credit Memo (SI or SV):** Exact mirror of the corresponding Debit Memo (Debits Sales/Service Sales and Output
     VAT; Credits AR Trade or AR Non-Trade, AR CWT, and AR CWV).
4. **Logs a Locked Period Adjustment (Sales Invoices only):** If the linked Sales Invoice's `TransactionDate` falls in
   an already-locked `SalesInvoice` period, IBSWeb records a `DebitMemo` or `CreditMemo` adjustment for the
   **Comparative Report**.

## 3. Edit, Unpost, Cancel, and Void

- **Edit** (`DebitMemoEdit` / `CreditMemoEdit`): Allowed while unposted (`For Approval of FM` or `For Posting`) if both
  the existing and new transaction dates are in open periods. You **cannot switch the source** between Sales Invoice
  and Service Invoice on edit. Saving resets status to **For Approval of FM** and clears any prior approval.
- **Unpost** (`DebitMemoUnpost` / `CreditMemoUnpost`): Allowed on a `Posted` memo if its period is still open. Deletes
  its GL entries and any linked `LockedPeriodAdjustment` row, reverts the invoice's balance and tax balances, and
  returns status to **For Approval of FM**.
- **Cancel** (`DebitMemoCancel` / `CreditMemoCancel`): Cancels an unposted memo (`For Approval of FM` or
  `For Posting`) → **Canceled**.
- **Void** (`Admin` only): Allowed on a `Posted` memo. Reverts the invoice balance and tax balances, writes mirror
  reversal GL entries dated today, logs a reversing `LockedPeriodAdjustment` for Sales Invoice memos if the current
  month's `SalesInvoice` period is posted, and sets status to **Voided**.
