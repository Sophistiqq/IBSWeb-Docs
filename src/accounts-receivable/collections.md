# Collection Receipts

A **Collection Receipt (CR)** records customer payment against one or more posted Sales Invoices or Service Invoices,
tracks withholding tax certificates, and follows the received funds through deposit, possible check return, and bank
clearing.

[![Collection Receipt flowchart: Create CR for single SI, multiple SIs, or Service Invoice, Post CR to book collection GL, Record Deposit, handle bounced check Return and Redeposit, Apply Clearing Date for bank deposit GL, and compute Cost of Money when delayed with commission.](images/flowchart-collections.png)](images/flowchart-collections.png)

*Select the flowchart to open it at full size. Note: IBSWeb also supports **Multiple Service Invoice** collections alongside the three branches shown.*

## 1. Choose the right collection mode

Open **A. Receivable → Collection Receipt** and pick either **For Sales** or **For Service**. IBSWeb supports four
creation modes:

| Mode                | Menu / Action                           | Department policy                                     |
|---------------------|-----------------------------------------|-------------------------------------------------------|
| **Single Sales**    | For Sales → New (Single Collection)     | `CollectionReceiptSingleCreateForSales`               |
| **Multiple Sales**  | For Sales → New (Multiple Collection)   | `CollectionReceiptMultipleCollectionCreateForSales`   |
| **Single Service**  | For Service → New (Single Collection)   | `CollectionReceiptCreateForService`                   |
| **Multiple Service**| For Service → New (Multiple Collection) | `CollectionReceiptCreateForService`                   |

## 2. Create a Collection Receipt

1. Select the **Customer** (loads only posted invoices with remaining balances).
2. Select one invoice (Single) or multiple invoices (Multiple) and enter the payment allocation per invoice. For
   Multiple Service collections, all selected Service Invoices must share the same document type (Documented or
   Undocumented) and no line may exceed its remaining balance.
3. Enter **Transaction Date**, **Reference# (Manual CR#)**, and optional **Batch#**.
4. Enter at least one **Form of Payment** line (total must be greater than `0`; for multiple collections, total payment
   must match the sum of invoice allocations):
   - **Cash:** amount.
   - **Check:** check date, check #, bank, branch, amount.
   - **Manager's Check:** check date, check #, bank, branch, amount.
   - **EWT:** expanded withholding tax withheld by the customer. Cannot exceed the invoice's remaining **CWT Balance**
     and **requires uploading BIR Form 2307**.
   - **WVAT:** withholding VAT withheld by the customer. Cannot exceed the invoice's remaining **CWV Balance** and
     **requires uploading BIR Form 2306**.
5. Click **Create**.

IBSWeb generates the CR number (`CR0000000001` / `CRU000000001`), saves the CR as **Pending**, and **reduces the
invoice's remaining balance immediately at creation** (even before posting).

- **Overpayment behavior:** On Single/Multiple Sales and Single Service collections, paying more than the remaining
  balance is permitted and marks the invoice **OverPaid**. On **Multiple Service** collections, overpayment is blocked.
- **Editing a draft:** Only a **Pending** CR can be edited (`EditForSales`, `MultipleCollectionEdit`, `EditForService`,
  `MultipleCollectionEditForService`). Editing restores the previous invoice balance before applying the revised
  amounts. Posted, canceled, or voided CRs cannot be edited.

## 3. Post the Collection Receipt

Open the CR's **Print** page and click **Post** (`CollectionReceiptPost` policy).

Posting enforces two gates:

1. **Open period:** The CR's `TransactionDate` must not fall in a locked `CollectionReceipt` period.
2. **No post-dated checks beyond the current month:** If **Check Date** is later than the **last day of the current
   month**, posting is blocked (`"Future-dated checks cannot be posted."`).

When posting succeeds, status becomes **Posted** and IBSWeb writes General Ledger entries **dated on the posting date
(today)** (`ModuleType = Collection`):

- **Dr** Cash in Bank (`101010100`, general—no bank sub-account yet) for Cash + Check + Manager's Check
- **Dr** Creditable Withholding Tax (`101060400`) for EWT, if any
- **Dr** Creditable Withholding VAT (`101060600`) for WVAT, if any
- **Cr** AR Trade (`101020100`, customer sub-account) for Cash + Check + Manager's Check
- **Cr** AR Trade – CWT (`101020200`) for EWT, and **Cr** AR Trade – CWV (`101020300`) for WVAT, if any

## 4. Deposit, return, redeposit, and clear

Only a **Posted** CR can move through banking:

1. **Add Deposit Info** (`CollectionReceiptAddDepositInfo` policy): Select an **active Bank Account** from the master
   file and enter the **Deposit Date**. Status becomes **Deposited**. (Applies to cash receipts as well as checks; no
   GL entry is written yet.)
2. **Apply Clearing Date** (`CollectionReceiptApplyClearingDate` policy): When the bank confirms funds have cleared,
   enter the **Clearing Date** on a `Deposited` or `Redeposited` CR. Status becomes **Cleared**, and IBSWeb writes two
   things:
   - **Bank transfer GL (dated on `ClearedDate`):** Dr Cash in Bank (`101010100`, **selected Bank Account sub-account**)
     / Cr Cash in Bank (`101010100`, general).
   - **Cost of Money penalty (when applicable):** For Sales Invoices whose **Deposit Date** is later than the invoice's
     **Due Date** and whose linked DR carries a commission, IBSWeb automatically computes a late-payment penalty:

     `Cost of Money = Net Payment × 3% × Delayed Days (excluding non-working days) ÷ 360`

     It reduces the DR's commission by that amount and posts a GL entry dated on `DepositedDate` under the DR reference
     (Dr AP Commission Payable `201010200` and mapped EWT if withheld; Cr COGS – Commission `503010x00`). This runs once
     per CR detail line.
3. **If a check bounces:** Click **Return Check** (`CollectionReceiptReturnCheck` policy) on a `Deposited` or
   `Redeposited` CR. IBSWeb clears the deposit date and sets status to **Returned**. When redeposited, click
   **Redeposit** (`CollectionReceiptRedeposit` policy) with the new bank and deposit date → **Redeposited**, after
   which **Apply Clearing Date** becomes available again.

## Corrections: Cancel, Unpost, and Void

- **Cancel** (`CollectionReceiptCancel`): Allowed only on `Pending` CRs. Restores the invoice balances and tax balances
  and sets status to `Canceled`.
- **Unpost** (`CollectionReceiptUnpost`): Checks that the CR's **Posted Date** period is open, deletes the CR's GL
  entries, and returns status to `Pending`. *Caution:* Unposting does not clear `DepositedDate`/`ClearedDate` and does
  not reverse Cost of Money entries posted under the DR reference—avoid unposting already-cleared CRs without
  accounting review.
- **Void** (`Admin` only): Allowed on active posted states (`Posted`, `Deposited`, `Returned`, `Redeposited`,
  `Cleared`). Reverses the CR's GL entries (dated today), restores all affected invoice and tax balances, and sets
  status to `Voided`.
