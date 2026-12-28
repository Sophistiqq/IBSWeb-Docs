# Sales and Service Invoices

After a Delivery Receipt reaches **For Invoicing**—or when billing a standalone non-fuel service—you issue either a
**Sales Invoice (SI)** for fuel sales or a **Service Invoice (SV)** for services (including Transaction Fees).

[![Invoicing flowchart: Fuel sales use a Sales Invoice that marks the DR Invoiced with no extra GL; Service fees use a Service Invoice, with Transaction Fee reversing original DR and RR GL entries before booking service revenue.](images/flowchart-invoicing.drawio.svg)](images/flowchart-invoicing.drawio.svg)

*Select the flowchart to open it at full size.*

## Sales Invoice (fuel sales)

Open **A. Receivable → Sales Invoice** and click **New** (`SalesInvoiceCreate` policy).

1. Choose **Documented** (`SI0000000001` series) or **Undocumented** (`SIU000000001` series) and select the
   **Customer**.
2. Select the customer's **COS**; IBSWeb loads the product, delivered price, payment terms, and eligible delivered DRs
   (`Status = For Invoicing` and not yet invoiced).
3. Select the **DR** to bill. Quantity, unit price, and withholding tax percentages load automatically from the DR.
4. Enter any **Discount** (cannot exceed the invoice amount) and **Remarks**, then click **Create**.

IBSWeb saves the Sales Invoice as **Pending**, computes the **Due Date** from the payment terms, and initializes its
**Balance**, **CWT Balance**, and **CWV Balance**.

### Posting a Sales Invoice

Open the invoice's **Print** page and click **Post** (`SalesInvoicePost` policy). Posting requires an open
`SalesInvoice` accounting period.

- Sets Sales Invoice status to **Posted**.
- Marks the linked Delivery Receipt as **Invoiced** (`HasAlreadyInvoiced = true`) so the same DR cannot be billed twice.
- **Accounting note:** Posting a Sales Invoice writes **no General Ledger entries**. Sales, AR Trade, Output VAT, COGS,
  Freight, and Commission were already posted to the GL when the DR was **Marked As Delivered**. The Sales Invoice is
  the billing and AR subledger anchor used for due dates, collections, and Debit/Credit Memos.

### Editing, unposting, canceling, and voiding a Sales Invoice

- **Edit** (`SalesInvoiceEdit`): Allowed on `Pending` invoices while the period is open; recalculates due date,
  balance, and tax balances.
- **Unpost** (`SalesInvoiceUnpost`): Allowed in an open period; reverts the SI to `Pending` and resets the linked DR
  back to `For Invoicing`. *(Verify no Collection Receipts or Memos reference the SI before unposting.)*
- **Cancel** (`SalesInvoiceCancel`): Cancels a `Pending` invoice (`Status = Canceled`, `PaymentStatus = Canceled`).
- **Void** (`Admin` only): Blocked if any non-voided Collection Receipt, Debit Memo, or Credit Memo references the SI.
  Sets SI to `Voided` and returns the linked DR to `For Invoicing`.

---

## Service Invoice (services and Transaction Fees)

Open **A. Receivable → Service Invoice** and click **New** (`ServiceInvoiceCreate` policy).

1. Choose **Documented** (`SV0000000001` series) or **Undocumented** (`SVU000000001` series), select the **Customer**,
   and select the **Service** from the Service master file.
2. Enter the billing **Period** (must not fall in a locked `ServiceInvoice` period), amount, and instructions.
3. **If the service is `TRANSACTION FEE`:**
   - Select the delivered **DR** (`For Invoicing`). IBSWeb suggests the fee based on the margin (`Delivered Price` minus
     PO cost, freight, and commission).
   - VAT is forced to **Exempt** with **no EWT and no WVAT**.
   - Unlike a Sales Invoice, creating a Transaction Fee Service Invoice marks the linked DR as **Invoiced immediately at
     Create time** (not at Post time).
4. Click **Create** to save as **Pending**.

### Posting a Service Invoice

Open the **Print** page and click **Post** (`ServiceInvoicePost` policy) in an open period. Unlike a Sales Invoice,
posting a Service Invoice **does write General Ledger entries** (`ModuleType = Sales`):

- **Current or past service period (`Period ≤ last day of current month`):** Dated on `Period`:
  - **Dr** AR Trade (`101020100`, customer sub-account) for net amount after EWT/WVAT
  - **Dr** AR Trade – CWT (`101020200`) and/or AR Trade – CWV (`101020300`) if applicable (WVAT uses 5%; EWT uses the
    Service master's percentage)
  - **Cr** the Service's **Current Service Sales** account (`CurrentAndPreviousNo`) for net of VAT
  - **Cr** Output VAT (`201030100`) if vatable
- **Future service period (`Period > last day of current month`):** Writes two dated sets of entries:
  1. **Dated today:** Debits AR Trade (and CWT/CWV) and credits the Service's **Unearned Service Income** account
     (`UnearnedNo`) plus Output VAT.
  2. **Dated on the future `Period`:** Debits **Unearned Service Income** and credits **Current Service Sales** so
     revenue recognizes automatically in the earned month.
- **Transaction Fee reversal:** When posting a `TRANSACTION FEE` Service Invoice, IBSWeb finds every original GL entry
  for the linked DR and all of its connected Receiving Reports and posts mirror reversing entries (Debit/Credit
  swapped) dated the **last day of each original entry's month**. That replaces the fuel sale/purchase/cost entries
  with the service fee revenue entry.

### Editing, unposting, canceling, and voiding a Service Invoice

- **Edit** (`ServiceInvoiceEdit`): Allowed on `Pending` invoices when both old and new periods are open. Changing the
  linked DR on a Transaction Fee restores the old DR to `For Invoicing`.
- **Unpost** (`ServiceInvoiceUnpost`): Allowed in an open period; removes the SV's GL entries (and removes the DR/RR
  reversal entries if Transaction Fee) and returns the SV to `Pending`. *(Note: Unposting leaves the Transaction Fee DR
  marked `Invoiced`; cancel, void, or edit the SV to release the DR.)*
- **Cancel** (`ServiceInvoiceCancel`): Requires an open period; sets `Canceled` and releases any linked DR back to
  `For Invoicing`.
- **Void** (`Admin` only): Blocked if referenced by any non-voided Collection Receipt (single or multiple), Debit Memo,
  or Credit Memo. Reverses the SV's GL entries (dated today), removes Transaction Fee DR/RR reversals, and resets the
  linked DR to `For Invoicing`.

With a posted invoice in hand, continue to [Collection Receipts](collections.md) or adjust the invoice using
[Debit and Credit Memos](memos.md).
