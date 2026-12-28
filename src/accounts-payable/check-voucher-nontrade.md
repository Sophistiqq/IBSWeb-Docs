# Check Voucher — Non-Trade

The **Non-Trade** module covers operating expenses (rent, utilities, supplies, professional fees), payroll, and cash
advances to employees or suppliers. It separates billing (**Non-Trade Invoice**) from cash release (**Non-Trade
Payment** and **Advances**).

[![Non-Trade Check Voucher flowchart: Non-Payroll invoices go through Accounting Manager approval while Payroll invoices start at For Posting; Payment CVs settle posted invoices, while Employee Advances post to Unliquidated before Liquidate and JV Liquidation, and Supplier Advances post directly to Posted.](images/flowchart-cv-nontrade.png)](images/flowchart-cv-nontrade.png)

*Select the flowchart to open it at full size. Note: Cash Advances are created directly from Non-Trade → Payment → New without requiring a prior Non-Trade Invoice.*

## Part 1 — Non-Trade Invoices

Non-Trade Invoices share the `INV000000001` (Documented) / `INVU00000001` (Undocumented) numbering series and split
into two menu items under **A. Payable → Check Voucher → Non-Trade → Invoice**:

### Non-Payroll Invoice (operating and supplier expenses)

1. Open **Invoice → Non-Payroll** and click **New** (`CheckVoucherNonTradeInvoiceCreate` policy).
2. Choose **Documented** or **Undocumented** (Undocumented requires answering whether another company documents it and
   choosing an active Company if Yes).
3. Select the non-trade **Supplier** (auto-fills Payee, Address, TIN, and pre-fills the supplier's default expense
   account), enter **PO# / SI#**, **Transaction Date**, **Particulars**, and optional file attachment.
4. Enter the **Accounting Entries** (Chart of Accounts lines with amounts and, where applicable, Customer, Supplier,
   Company, or Bank Account sub-accounts). IBSWeb computes Input VAT and EWT lines automatically.
5. Click **Create**. Status starts at **For Approval**.
6. **Accounting Manager Approval** (`AccountingManager` or `Admin`): Opens the invoice and clicks **Approve** → status
   moves to **For Posting**.
   - *Note:* Editing a `For Posting` Non-Payroll invoice resets it back to **For Approval** and clears the prior
     approval.

### Payroll Invoice (wages, salaries, and government remittances)

1. Open **Invoice → Payroll** and click **New** (`CheckVoucherNonTradePayrollInvoiceCreate` policy).
2. Enter the payroll invoice details and debit/credit lines. Government payable lines—SSS (`201030540`), PhilHealth
   (`201030530`), Pag-IBIG (`201030520`), BIR (`201030300`, `201030210`–`201030250`), and AP Non-Trade
   (`201020200`)—map to their corresponding supplier sub-accounts so each payee can be settled separately.
3. Click **Create**. **Payroll invoices bypass Accounting Manager approval** and start directly at **For Posting**.

### Posting a Non-Trade Invoice (Non-Payroll or Payroll)

Open the invoice's **Print** page and click **Post** (`CheckVoucherNonTradeInvoicePost` or
`CheckVoucherNonTradePayrollInvoicePost` policy) in an open `CheckVoucher` period:

- Status moves from **For Posting** to **For Payment**.
- **GL entries written (`ModuleType = Disbursement`):**
  - Non-Payroll: Dr selected expense/asset accounts (net of VAT) and VAT Input (`101060200`); Cr AP Non-Trade
    (`201020200`, supplier sub-account) for net invoice payable and EWT Payable (`201030210`–`201030240`, BIR
    sub-account).
  - Payroll: Posts the balanced payroll debit/credit lines as entered.
- **Unpost:** Requires an open period and is **blocked if any payment exists** against the invoice.
- **Cancel / Void:** `Cancel` stops unposted drafts; `Void` (`Admin` only) reverses GL entries dated today.

---

## Part 2 — Non-Trade Payment and Advances

Open **A. Payable → Check Voucher → Non-Trade → Payment** (`CVN000000001` Documented / `CVNU00000001` Undocumented).
Click **New** to choose one of three flows:

### 1. Payment against posted invoices

Use `CheckVoucherNonTradePaymentCreate` to settle one or more `For Payment` Non-Trade or Payroll invoices:

1. Select the **Supplier** (loads posted invoices with remaining balances).
2. Tick one or more invoices and enter the amount to pay against each (partial payments are allowed; each amount cannot
   exceed the remaining balance).
   - **Matching documentation rule:** All selected invoices on one Payment CV must share the exact same **Document
     Type** and **Undocumented-by-other-company** classification; the Payment CV inherits that classification
     automatically.
3. Enter **Bank**, **Check No.** (checked per bank against active CVs), **Check Date**, **Transaction Date**,
   **Particulars**, and optional attachment, then click **Create** (`For Posting`).
4. Open **Print** and click **Post** (`CheckVoucherNonTradePaymentPost`) in an open period:
   - Status becomes **Posted**.
   - Any invoice whose total posted payments reach its full `InvoiceAmount` automatically changes from **For Payment**
     to **Paid**.
   - **GL entries written (`ModuleType = Disbursement`):** Dr AP Non-Trade (`201020200`, or the payroll payable account,
     supplier sub-account) / Cr Cash in Bank (`101010100`, bank sub-account).

### 2. Advances to Employee

Use **New → Advances to Employee** (`CheckVoucherNonTradePaymentCreateAdvancesToEmployee` policy) when releasing cash
before expense receipts exist:

1. Choose Documented/Undocumented (with other-company classification if Undocumented), pick an active **Employee**
   (from Suppliers with `Category = Employee`), and enter the amount, bank, check details, and particulars.
2. Save (`For Posting`) and **Post** in an open period:
   - Status moves to **Unliquidated** (not `Posted`).
   - **GL entries written:** Dr **Advances to Officers & Employees** (`101020400`, employee sub-account) / Cr Cash in
     Bank (`101010100`, bank sub-account). No VAT or EWT is recorded at advance release.
3. **Liquidate:** When the employee submits receipts, click **Liquidate** (`CheckVoucherNonTradePaymentLiquidateAdvances`)
   and enter the liquidation date → status becomes **Liquidated**.
   - *Important:* Clicking **Liquidate** closes the advance status only—it writes **no GL entry**. Record the actual
     expense accounts using a **Liquidation Journal Voucher** while the advance is `Unliquidated`. See
     [Journal Vouchers](journal-vouchers.md).

### 3. Advances to Supplier

Use **New → Advances to Supplier** (`CheckVoucherNonTradePaymentCreateAdvancesToSupplier` policy) for prepayments to
trade or non-trade suppliers (`Category ≠ Employee`):

1. Choose Documented/Undocumented, pick the **Supplier**, and enter the gross amount, bank, check details, and
   particulars.
   - **EWT rule:** For non-`Non-Trade` suppliers (such as Trade fuel suppliers), IBSWeb computes EWT from the supplier's
     withholding percentage and sets `CheckAmount = Gross Amount − EWT`. For `Non-Trade` suppliers, no EWT is deducted
     at advance time.
2. Save (`For Posting`) and **Post** in an open period:
   - Status moves directly to **Posted** (supplier advances do not use the employee `Unliquidated` / `Liquidated` flow).
   - **GL entries written:** Dr **Advances to Supplier** (`101060100`, supplier sub-account) for gross amount / Cr
     mapped EWT (if any) / Cr Cash in Bank (`101010100`, bank sub-account) for net check amount.
   - Posted supplier advances can then be applied against [Trade Check Vouchers](check-voucher-trade.md).

## Corrections and next step

- **Unpost** (`CheckVoucherNonTradePaymentUnpost`): Blocked if the `CheckVoucher` period is closed **or** if a **DCR
  Date** has been recorded in Treasury Disbursement. Deletes GL entries, returns status to `For Posting`, and resets
  paid linked invoices to `For Payment`.
- **Cancel** (`CheckVoucherNonTradePaymentCancel`): Cancels a `For Posting` CV and restores linked invoice paid amounts.
- **Void** (`Admin` only): Reverses GL entries dated today, restores linked invoice paid amounts, and sets status to
  `Voided`.

All posted Payment and Advance CVs continue to [Treasury Disbursement](disbursement.md).
