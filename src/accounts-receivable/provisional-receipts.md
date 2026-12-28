# Provisional Receipts

A **Provisional Receipt (PR)** records a non-trade or miscellaneous collection that does not settle a Sales Invoice or
Service Invoice—such as intercompany reimbursements, employee repayments, or categorized bank receipts.

[![Provisional Receipt flowchart: Create PR with Category, optional/required Tag, and payment; Post PR to book Cash and Category Credit GL; Add Deposit Info; handle bounced check Return and Redeposit; Apply Clearing Date for bank clearing transfer GL.](images/flowchart-provisional-receipts.drawio.svg)](images/flowchart-provisional-receipts.drawio.svg)

*Select the flowchart to open it at full size.*

## Prerequisites: Collection Categories

Every Provisional Receipt requires an active **Collection Category**, which determines:

- The **General Ledger credit account** used when the receipt is posted.
- Whether tagging a **Company**, **Employee**, or **Bank Account** is not allowed, optional, or required.

Once any Provisional Receipt uses a category, its credit account and tagging rules are locked to protect audit history.

## 1. Create a Provisional Receipt

Open **A. Receivable → Provisional Receipt** and click **New Receipt**.

1. Select **Documented** or **Undocumented** and choose the **Collection Category**.
2. Complete the **Tagging** section if allowed or required:
   - Tagging a **Company** or **Employee** automatically fills the **Payer Name** and **Payer Address**.
   - Tagging a **Bank Account**—or leaving the receipt untagged—requires manually entering **Received From (Payer
     Name)**.
3. Enter the **Transaction Date**, **Reference#**, remarks, and payment amounts (**Cash**, **Check**, **Manager's
   Check**, **EWT**, and/or **WVAT**).
4. Click **Create** to save as **Pending**. Only **Pending** PRs in an open period can be edited.

## 2. Post, deposit, return, and clear

1. **Post:** Open **Print** and click **Post** (blocked if the period is closed or if a check is dated beyond the
   current month). Status becomes **Posted** and IBS writes Cash in Bank (general), CWT/CWV, and the category's
   credit account to the [General Ledger](../accounting-and-reports/general-ledger.md) dated on the posting date.
2. **Add Deposit Info:** Select an active bank account and enter the deposit date → **Deposited**.
3. **Apply Clearing Date:** Enter the clearing date → **Cleared**. IBS transfers Cash in Bank onto the specific
   deposit bank account. (There is no Cost of Money penalty on Provisional Receipts.)
4. **Bounced checks:** Use **Return Check** → **Returned**, then **Redeposit** → **Redeposited** before clearing.

*Note:* An active Provisional Receipt tagged to an **Employee** can be referenced when preparing a **Liquidation
Journal Voucher** for that employee. See [Journal Vouchers](../accounts-payable/journal-vouchers.md).

## Corrections: Cancel, Unpost, and Void

- **Cancel:** Cancels a **Pending** PR.
- **Unpost:** Requires an open accounting period; deletes the PR's GL entries and returns status to **Pending**.
- **Void** (Admin only): Reverses GL entries dated today and sets status to **Voided**.
