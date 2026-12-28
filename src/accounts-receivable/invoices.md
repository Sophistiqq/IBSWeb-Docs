# Sales and Service Invoices

After a Delivery Receipt reaches **For Invoicing**—or when billing a standalone non-fuel service—you issue either a
**Sales Invoice (SI)** for fuel sales or a **Service Invoice (SV)** for services (including Transaction Fees).

[![Invoicing flowchart: Fuel sales use a Sales Invoice that marks the DR Invoiced with no extra GL; Service fees use a Service Invoice, with Transaction Fee reversing original DR and RR GL entries before booking service revenue.](images/flowchart-invoicing.drawio.svg)](images/flowchart-invoicing.drawio.svg)

*Select the flowchart to open it at full size.*

## Sales Invoice (fuel sales)

Open **A. Receivable → Sales Invoice** and click **New**.

1. Choose **Documented** or **Undocumented** and select the **Customer**.
2. Select the customer's **COS**; IBS loads the product, delivered price, payment terms, and eligible delivered DRs
   (**For Invoicing** and not yet billed).
3. Select the **DR** to bill. Quantity, unit price, and withholding tax rates load automatically from the DR.
4. Enter any **Discount** (cannot exceed the invoice total) and **Remarks**, then click **Create**.

IBS saves the Sales Invoice as **Pending**, computes its **Due Date** from payment terms, and initializes the
invoice balance and withholding tax balances.

### Posting a Sales Invoice

Open the invoice's **Print** page and click **Post** (requires an open accounting period):

- Sets Sales Invoice status to **Posted**.
- Marks the linked Delivery Receipt as **Invoiced** so the same delivery cannot be billed twice.
- **Accounting note:** Posting a Sales Invoice writes **no additional General Ledger entries**. Sales, AR Trade, Output
  VAT, COGS, Freight, and Commission were already posted when the DR was marked delivered. The Sales Invoice serves as
  the billing document for due dates, collections, and Debit/Credit Memos.

### Corrections

- **Edit:** Allowed on **Pending** invoices in an open period; recalculates due date and balances.
- **Unpost:** Allowed in an open period; reverts the SI to **Pending** and returns the linked DR to **For Invoicing**.
- **Cancel:** Cancels a **Pending** invoice.
- **Void** (Admin only): Blocked if any active Collection Receipt, Debit Memo, or Credit Memo references the invoice.
  Returns the linked DR to **For Invoicing**.

---

## Service Invoice (services and Transaction Fees)

Open **A. Receivable → Service Invoice** and click **New**.

1. Choose **Documented** or **Undocumented**, select the **Customer**, and select the **Service**.
2. Enter the billing **Period** (must be in an open accounting period), amount, and instructions.
3. **If the service is `TRANSACTION FEE`:**
   - Select the delivered **DR** (**For Invoicing**). IBS suggests the fee based on the margin (selling price minus
     PO cost, freight, and commission).
   - VAT is set to **Exempt** with no EWT or WVAT.
   - Creating a Transaction Fee Service Invoice marks the linked DR as **Invoiced immediately at creation**.
4. Click **Create** to save as **Pending**.

### Posting a Service Invoice

Open the **Print** page and click **Post** in an open period. Unlike a Sales Invoice, posting a Service Invoice writes
**General Ledger entries**:

- **Current or past service period:** Records AR Trade (and CWT/CWV if applicable) against **Current Service Sales**
  and **Output VAT** (if vatable).
- **Future service period:** Records **Unearned Service Income** today and schedules an automatic transfer into
  **Current Service Sales** dated in the future billing period.
- **Transaction Fee reversal:** Reverses all original General Ledger entries from the linked DR and its connected
  Receiving Reports (dated the last day of each original entry's month) so the fuel trade entries are replaced by the
  service fee revenue.

See [General Ledger (GL)](../accounting-and-reports/general-ledger.md) for the exact Debit and Credit lines.

### Corrections

- **Edit:** Allowed on **Pending** invoices when both old and new periods are open.
- **Unpost:** Allowed in an open period; deletes the Service Invoice's GL entries (and any Transaction Fee DR/RR
  reversals) and returns status to **Pending**.
- **Cancel:** Allowed on **Pending** invoices in an open period; releases any linked DR back to **For Invoicing**.
- **Void** (Admin only): Blocked if referenced by any active Collection Receipt, Debit Memo, or Credit Memo. Reverses
  GL entries dated today and returns any linked DR to **For Invoicing**.

Once posted, continue to [Collection Receipts](collections.md) or adjust the bill with
[Debit and Credit Memos](memos.md).
