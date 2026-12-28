# Journal Vouchers

A **Journal Voucher (JV)** records accounting adjustments linked to a posted Check Voucher. Open **A. Payable → Journal
Voucher** and click **New** to choose one of four adjustment types.

[![Journal Voucher flowchart: Create JV linked to a posted CV; Liquidation is approved by the Accounting or Management Accounting Manager while Accrual, Amortization (2–60 months), and Reclass are approved by the Management Accounting Manager, then posted to the General Ledger.](images/flowchart-jv.drawio.svg)](images/flowchart-jv.drawio.svg)

*Select the flowchart to open it at full size.*

## Four Journal Voucher types

| JV Type | Source CV required | Approval | Purpose |
|---|---|---|---|
| **Liquidation** | Posted **Unliquidated** Employee Advance CV | Accounting Manager,<br>Management Accounting Manager,<br>or Admin | Moves employee cash advances into actual expense accounts |
| **Accrual** | Posted Non-Trade Invoicing CV | Management Accounting Manager<br>or Admin | Records incurred expenses whose vendor bill arrives later |
| **Amortization** | Posted Non-Trade Invoicing CV | Management Accounting Manager<br>or Admin | Spreads prepaid expenses across 2–60 months |
| **Reclass** | Posted Invoicing or Payment CV | Management Accounting Manager<br>or Admin | Moves an amount from one account to another |

### 1. Liquidation (settling employee advances)

1. Select the **Employee** and the **Unliquidated** Advance CV.
2. Optionally link an active **Provisional Receipt** tagged to that employee as a PR reference (the JV remains tied to
   the selected CV).
3. Enter the expense debit lines (such as transportation or lodging) and the balancing credit line. Lines touching
   **Advances to Employees** are automatically tagged with the employee's name.

### 2. Accrual (unbilled expenses)

1. Select the posted **Invoicing CV** and pick an **Accrued** expense account (tagged with the source CV's supplier).
2. IBS builds read-only expense debit lines from the source CV, credits the chosen accrued account, and pre-fills the
   particulars (*"Accrual of 'X' for the month of MMM YYYY"*).
3. **Auto Reverse Next Month (optional):** Tick this box if the accrual should reverse automatically in the following
   month. Reversal entries are posted automatically during **Monthly Period Closure**, dated the **1st day of the next
   month**. If left unchecked, no automatic reversal is created.

### 3. Amortization (prepaid expenses over multiple months)

1. Select the posted **Invoicing CV** and the **Prepaid Expenses** account.
2. Choose an expense account from the source CV, enter **Particulars** (saved as written), and choose the **Number of
   Months** (**2, 3, 6, 12, 24, 36, or 60**). IBS computes the monthly share.
3. Saving creates the first month's JV and registers the monthly schedule. Each time **Monthly Period Closure** runs,
   IBS automatically generates the next month's **Pending** Amortization JV dated the **1st day of the next month**
   until the schedule finishes.

### 4. Reclass (account reclassification)

Select the source **CV** and enter balanced debit and credit lines with optional sub-accounts to reclassify an amount
between accounts.

## Approval and posting

1. User-created JVs start at **For Approval**.
2. The authorized manager opens **Print** and clicks **Approve** → status moves to **Pending**.
3. Open the approved JV and click **Post** in an open accounting period. IBS verifies that total debits equal total
   credits, sets status to **Posted**, and writes all lines to the
   [General Ledger](../accounting-and-reports/general-ledger.md).

## Edit, Unpost, Cancel, and Void

- **Edit:** Allowed on unposted JVs in an open period. Editing an **Accrual** resets it to **For Approval**.
- **Unpost:** Allowed on **Posted** JVs in an open period; removes GL entries and returns status to **Pending**.
- **Cancel:** Cancels an unposted JV in an open period.
- **Void** (Admin only): Writes mirror reversal GL entries dated today and marks status **Voided**.
