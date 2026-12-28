# Check Voucher — Non-Trade

The **Non-Trade** module covers operating expenses (rent, utilities, supplies, professional fees), payroll, and cash
advances to employees or suppliers. It separates billing (**Non-Trade Invoice**) from cash release (**Non-Trade
Payment** and **Advances**).

[![Non-Trade Check Voucher flowchart: Non-Payroll invoices go through Accounting Manager approval while Payroll invoices start at For Posting; Payment CVs settle posted invoices, while standalone Cash Advances post to Posted (Supplier) or Unliquidated (Employee) before P8 Disbursement, P7 JV Liquidation, and Liquidate.](images/flowchart-cv-nontrade.drawio.svg)](images/flowchart-cv-nontrade.drawio.svg)

*Select the flowchart to open it at full size.*

## Part 1 — Non-Trade Invoices

Open **A. Payable → Check Voucher → Non-Trade → Invoice** and choose **Non-Payroll** or **Payroll**:

### Non-Payroll Invoice (operating and supplier expenses)

1. Click **New** and choose **Documented** or **Undocumented** (Undocumented requires stating whether another company
   documents it and selecting that active company if Yes).
2. Select the non-trade **Supplier** (auto-fills Payee, Address, TIN, and default expense account), enter **PO# / SI#**,
   **Transaction Date**, **Particulars**, and optional attachment.
3. Enter the expense accounting lines (with Customer, Supplier, Company, or Bank Account sub-accounts where
   applicable). IBS computes Input VAT and EWT lines automatically.
4. Click **Create**. Status starts at **For Approval**.
5. **Accounting Manager Approval** (Accounting Manager or Admin): Reviews and clicks **Approve** → status moves to
   **For Posting**. *(Editing a For Posting Non-Payroll invoice returns it to For Approval.)*

### Payroll Invoice (wages, salaries, and government remittances)

1. Open **Invoice → Payroll** and click **New**.
2. Enter payroll details and debit/credit lines. Government remittances (SSS, PhilHealth, Pag-IBIG, BIR) and payroll
   payables are tracked per payee so each remittance can be paid separately.
3. Click **Create**. **Payroll invoices bypass Accounting Manager approval** and start directly at **For Posting**.

### Posting a Non-Trade Invoice

Open **Print** and click **Post** in an open accounting period:

- Status moves from **For Posting** to **For Payment**.
- Posts the expense, Input VAT, AP Non-Trade, and EWT Payable entries to the
  [General Ledger](../accounting-and-reports/general-ledger.md).
- **Unpost** requires an open period and is **blocked once any payment exists** against the invoice. **Cancel** stops
  unposted drafts; **Void** (Admin only) reverses GL entries dated today.

---

## Part 2 — Non-Trade Payment and Advances

Open **A. Payable → Check Voucher → Non-Trade → Payment** and click **New** to choose one of three flows:

### 1. Payment against posted invoices

1. Select the **Supplier** (loads posted invoices with remaining balances).
2. Tick one or more invoices and enter the amount to pay against each (partial payments are allowed). All selected
   invoices on one Payment CV must share the same **Document Type** and **other-company documentation** classification.
3. Enter **Bank**, **Check No.** (checked per bank against active CVs), **Check Date**, **Transaction Date**,
   **Particulars**, and optional attachment, then click **Create** (**For Posting**).
4. Open **Print** and click **Post** in an open period:
   - Status becomes **Posted**, fully settled invoices automatically change from **For Payment** to **Paid**, and IBS
     posts **AP Non-Trade** against **Cash in Bank** in the General Ledger.

### 2. Advances to Employee

Standalone cash advance released before expense receipts exist (no Non-Trade Invoice required):

1. Choose **New → Advances to Employee**, select the document type (and other-company classification if Undocumented),
   pick the **Employee**, and enter amount, bank, check details, and particulars.
2. Save (**For Posting**) and **Post** in an open period:
   - Status becomes **Unliquidated** and IBS posts **Advances to Employees** against **Cash in Bank**.
3. **Expense accounting & closing:**
   - While the advance is **Unliquidated**, record the actual expenses using a **Liquidation Journal Voucher** (see
     [Journal Vouchers](journal-vouchers.md)).
   - Once receipts are accounted for, open the advance CV and click **Liquidate** (entering the liquidation date) to
     close its status to **Liquidated**. Clicking **Liquidate** updates status only and writes no GL entry.

### 3. Advances to Supplier

Standalone prepayment to a trade or non-trade supplier (no Non-Trade Invoice required):

1. Choose **New → Advances to Supplier**, select the document type, pick the **Supplier**, and enter gross amount,
   bank, check details, and particulars.
   - For **Trade** suppliers, IBS deducts EWT based on the supplier's tax rate (Check Amount = Gross Amount − EWT). For
     **Non-Trade** suppliers, no EWT is deducted at advance release.
2. Save (**For Posting**) and **Post** in an open period:
   - Status moves directly to **Posted** and posts **Advances to Suppliers** against **Cash in Bank** (and EWT if
     applicable). Posted supplier advances can then be applied against [Trade Check Vouchers](check-voucher-trade.md).

## Corrections and next step

- **Unpost:** Blocked if the accounting period is closed **or** if a **DCR Date** is recorded in Treasury Disbursement.
  Deletes GL entries, returns status to **For Posting**, and reverts paid invoices to **For Payment**.
- **Cancel:** Cancels a **For Posting** CV and restores linked invoice balances.
- **Void** (Admin only): Reverses GL entries dated today, restores linked invoice balances, and marks status
  **Voided**.

All posted Payment and Advance CVs continue to [Treasury Disbursement](disbursement.md).
