# Debit and Credit Memos

Use a **Debit Memo (DM)** or **Credit Memo (CM)** to adjust a posted Sales Invoice or Service Invoice without issuing a
replacement bill:

- **Debit Memo (DM):** The customer owes **more** (for example, an upward price adjustment or underbilling). Posting
  **increases** the invoice balance.
- **Credit Memo (CM):** The customer owes **less** (for example, a downward price adjustment, allowance, or return).
  Posting **decreases** the invoice balance.

[![Debit Memo and Credit Memo flowchart: choose Debit Memo (increases balance) or Credit Memo (decreases balance), then route to Finance Manager Approve and Post, which adjusts the invoice balance and posts GL entries.](images/flowchart-memos.drawio.svg)](images/flowchart-memos.drawio.svg)

*Select the flowchart to open it at full size.*

## 1. Create a Debit Memo or Credit Memo

Open **A. Receivable → Debit Memo** (or **Credit Memo**) and click **New**.

Choose the invoice source:

- **Sales Invoice:** Pick the posted Sales Invoice, then enter **Quantity** and **Adjusted Price (SRP/Adjustment)**.
  IBS computes the memo amount as Quantity × Adjusted Price and inherits the invoice's Documented/Undocumented
  series.
- **Service Invoice:** Pick the posted Service Invoice, then enter the billing **Period** (YYYY-MM) and **Amount**.

Enter the required **Description** and optional **Remarks**, then click **Create**.

- **One pending memo per invoice:** IBS blocks creating a new DM or CM if the same Sales Invoice or Service Invoice
  already has an unposted DM or CM awaiting approval or posting. Post, cancel, or void the earlier memo first.
- **Initial status:** Every new memo starts as **For Approval of FM** with no General Ledger entries yet.

## 2. Finance Manager approval and posting (one step)

On the memo's **Print** page, the **Finance Manager** (or Admin) clicks **Approve & Post**. In one step, IBS:

1. Records approval and sets status directly to **Posted**.
2. **Adjusts the linked invoice balance immediately** (DM adds to the balance; CM subtracts from it) and recalculates
   the invoice's withholding tax balances.
3. **Posts the adjustment to the General Ledger** dated on the memo's transaction date (see
   [General Ledger (GL)](../accounting-and-reports/general-ledger.md)).
4. **Tracks locked-period adjustments (Sales Invoices):** If the linked Sales Invoice falls in a locked accounting
   month, IBS records the adjustment for the Comparative Report.

## 3. Edit, Unpost, Cancel, and Void

- **Edit:** Allowed while unposted in an open period (you cannot switch between Sales Invoice and Service Invoice on
  edit). Saving returns the memo to **For Approval of FM**.
- **Unpost:** Allowed on a **Posted** memo in an open period. Removes its GL entries, restores the invoice balance, and
  returns status to **For Approval of FM**.
- **Cancel:** Cancels an unposted draft.
- **Void** (Admin only): Reverts the invoice balance, writes mirror reversal GL entries dated today, and sets status to
  **Voided**.
