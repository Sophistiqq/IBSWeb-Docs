# Collection Receipts

A **Collection Receipt (CR)** records customer payment against one or more posted Sales Invoices or Service Invoices,
collects withholding tax certificates, and tracks funds through deposit, bounced check handling, and bank clearing.

[![Collection Receipt flowchart: Create CR for single SI, multiple SIs, or Service Invoice (single or multiple SVs), Post CR to book collection GL, Record Deposit, handle bounced check Return and Redeposit, Apply Clearing Date for bank clearing transfer GL, and compute Cost of Money on delayed Sales Invoices with commission.](images/flowchart-collections.drawio.svg)](images/flowchart-collections.drawio.svg)

*Select the flowchart to open it at full size.*

## 1. Choose the collection mode

Open **A. Receivable → Collection Receipt** and choose the applicable option:

| Collection mode | Navigation | When to use |
|---|---|---|
| **Single Sales** | For Sales<br>↓<br>New (Single Collection) | Customer pays one posted Sales Invoice |
| **Multiple Sales** | For Sales<br>↓<br>New (Multiple Collection) | Customer pays several Sales Invoices on one receipt |
| **Single Service** | For Service<br>↓<br>New (Single Collection) | Customer pays one posted Service Invoice |
| **Multiple Service** | For Service<br>↓<br>New (Multiple Collection) | Customer pays several Service Invoices on one receipt |

## 2. Create a Collection Receipt

1. Select the **Customer** (loads posted invoices with remaining balances).
2. Select one or more invoices and enter the payment allocation per invoice. For Multiple Service collections, all
   selected invoices must share the same Documented/Undocumented type and cannot exceed their remaining balances.
3. Enter the **Transaction Date**, **Reference# (Manual CR#)**, and optional **Batch#**.
4. Enter at least one **Form of Payment** line (for multiple collections, total payment must match the sum of invoice
   allocations):
   - **Cash:** amount.
   - **Check / Manager's Check:** check date, check #, bank, branch, and amount.
   - **EWT:** cannot exceed the invoice's remaining CWT balance and **requires uploading BIR Form 2307**.
   - **WVAT:** cannot exceed the invoice's remaining CWV balance and **requires uploading BIR Form 2306**.
5. Click **Create**.

IBS saves the CR as **Pending** and **reduces the invoice balance immediately at creation**.

- **Overpayment:** Single/Multiple Sales and Single Service collections allow overpayment (marking the invoice
  **OverPaid**). Multiple Service collections block overpayment.
- **Editing:** Only **Pending** CRs can be edited (restoring the prior invoice balance before applying revised
  amounts). Posted, canceled, or voided CRs cannot be edited.

## 3. Post the Collection Receipt

Open the CR's **Print** page and click **Post**. Posting requires:

1. An **open accounting period** for the receipt date.
2. **No post-dated checks beyond the current month:** If the check date is later than the last day of the current
   month, posting is blocked.

Posting moves the CR to **Posted** and records Cash in Bank (general), CWT/CWV, and AR Trade reductions in the
[General Ledger](../accounting-and-reports/general-ledger.md) dated on the posting date.

## 4. Deposit, return, redeposit, and clear

Only a **Posted** CR can move through banking:

1. **Add Deposit Info:** Select an active **Bank Account** and enter the **Deposit Date** → **Deposited** (applies to
   both cash and checks).
2. **Apply Clearing Date:** Once the bank confirms clearing, enter the **Clearing Date** on a **Deposited** or
   **Redeposited** CR → **Cleared**. IBS:
   - Posts the bank clearing transfer moving Cash in Bank onto the specific deposit bank account.
   - **Cost of Money penalty (late Sales Invoice payments):** If the deposit date is later than the Sales Invoice's due
     date and the linked Delivery Receipt carries a commission, IBS automatically deducts a late-payment penalty
     from the DR's commission:

     `Cost of Money = Net Payment × 3% × Delayed Days (excluding non-working days) ÷ 360`
3. **If a check bounces:** Click **Return Check** on a **Deposited** or **Redeposited** CR → **Returned** (clears the
   deposit date). When redeposited, click **Redeposit** with the new bank and date → **Redeposited**, then **Apply
   Clearing Date** once it clears.

## Corrections: Cancel, Unpost, and Void

- **Cancel:** Cancels a **Pending** CR and restores the affected invoice balances.
- **Unpost:** Requires an open accounting period; removes the CR's GL entries and returns status to **Pending**.
- **Void** (Admin only): Reverses GL entries dated today, restores all affected invoice balances, and marks the CR
  **Voided**.
