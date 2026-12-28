# Journal Vouchers

A **Journal Voucher (JV)** records accounting adjustments linked to a posted Check Voucher (`JV0000000001` Documented /
`JVU000000001` Undocumented). Open **A. Payable → Journal Voucher** and click **New** to pick one of four JV types.

[![Journal Voucher flowchart: Create JV linked to a posted CV; Liquidation is approved by the Accounting or Management Accounting Manager while Accrual, Amortization (2–60 months), and Reclass are approved by the Management Accounting Manager, then posted to the General Ledger.](images/flowchart-jv.drawio.svg)](images/flowchart-jv.drawio.svg)

*Select the flowchart to open it at full size.*

## Four Journal Voucher types

| Type             | Policy (Create / Edit)                            | Source CV required                             | Approval role(s)                                   |
|------------------|---------------------------------------------------|------------------------------------------------|----------------------------------------------------|
| **Liquidation**  | `JournalVoucherCreateLiquidation` / `EditLiquidation` | Posted, `Unliquidated` Employee Advance CV     | `AccountingManager`, `ManagementAccountingManager`, `Admin` |
| **Accrual**      | `JournalVoucherCreateAccrual` / `EditAccrual`     | Posted Non-Trade Invoicing CV                  | `ManagementAccountingManager`, `Admin`             |
| **Amortization** | `JournalVoucherCreateAmortization` / `EditAmortization` | Posted Non-Trade Invoicing CV             | `ManagementAccountingManager`, `Admin`             |
| **Reclass**      | `JournalVoucherCreateReclass` / `EditReclass`     | Posted Invoicing or Payment CV                 | `ManagementAccountingManager`, `Admin`             |

### 1. Liquidation (settling employee advances)

Moves an unliquidated employee cash advance into the actual expense accounts supported by receipts:

1. Select the **Employee** and the `Unliquidated` **Advance CV**.
2. Optionally select a non-canceled, non-voided **Provisional Receipt** tagged to that employee as a PR reference (the
   JV remains linked to the selected CV).
3. Enter the expense debit lines (such as transportation or lodging) and the balancing credit line. Any line hitting an
   `"Advances to Employees"` account is automatically tagged with the advance's payee sub-account.

### 2. Accrual (unbilled expenses)

Records an incurred expense whose vendor bill arrives in a later month:

1. Select the posted **Invoicing CV** (the JV inherits its Documented/Undocumented type) and select an **Accrued** leaf
   account (Chart of Accounts leaf entries whose name contains `"Accrued"`, tagged with the source CV's supplier).
2. IBSWeb builds read-only expense debit lines from the source CV, credits the chosen accrued account, and writes
   particulars in the format `Accrual of '<X>' for the month of MMM YYYY`.
3. **Auto Reverse Next Month (opt-in):** Tick **Auto Reverse Next Month** if the accrual should reverse automatically
   in the following month.
   - *When reversal actually runs:* The reversal is **not** created when you post the JV. Instead, when an Administrator
     runs **Monthly Period Closure** for that month, IBSWeb writes mirror reversing GL entries dated the **1st day of
     the next month** (`Description = "Reversal of <Particulars>"`) for every posted JV flagged `AutoReverseNextMonth`,
     and then clears the flag. If left unchecked, no automatic reversal occurs.

### 3. Amortization (prepaid expenses over multiple months)

Spreads a prepaid expense (such as insurance or annual subscriptions) across a fixed schedule:

1. Select the posted **Invoicing CV** and the **Prepaid Expenses** leaf account (tagged to the source CV's supplier).
2. Choose an available expense account from the source CV, enter **Particulars** (saved as written), and select the
   **Number of Months** (`2`, `3`, `6`, `12`, `24`, `36`, or `60`). IBSWeb computes the monthly share.
3. Saving creates the first month's JV and an active **Amortization Schedule** (`JvAmortizationSetting`).
4. **Subsequent months:** Each time an Administrator closes a month in **Monthly Period Closure**, IBSWeb automatically
   generates the next month's Amortization JV dated the **1st day of the next period** (`Status = Pending`,
   `CreatedBy = "SYSTEM GENERATED"`) until all occurrences complete. System-generated monthly JVs are reviewed and posted
   directly (they cannot be edited through `EditAmortization` because the schedule belongs to the originating JV).

### 4. Reclass (account reclassification)

Moves an amount from one Chart of Accounts line to another against a posted Invoicing or Payment CV:

1. Select the source **CV**.
2. Enter balanced debit and credit lines with optional sub-accounts.

## Approval and posting

1. Every user-created JV starts at **For Approval**. (Dashboard queues split them into **JV Approval** for Liquidation
   JVs and **MA Approval (JV)** for Accrual, Amortization, and Reclass JVs.)
2. The authorized manager opens the JV **Print** page and clicks **Approve** → status moves to **Pending**.
3. Open the approved JV and click **Post** (`JournalVoucherPost` policy) while the `JournalVoucher` period is open:
   - Status moves to **Posted**.
   - IBSWeb verifies that total debits equal total credits and writes all JV lines to the **General Ledger**
     (`ModuleType = Journal`, counterparty set to the source CV's supplier where applicable).

## Edit, Unpost, Cancel, and Void

- **Edit:** Allowed on unposted JVs in an open period. Saving an **Accrual** edit resets status back to
  `For Approval`; editing Liquidation, Amortization, or Reclass JVs retains their current unposted status.
- **Unpost** (`JournalVoucherUnpost`): Allowed on `Posted` JVs in an open `JournalVoucher` period. Deletes the JV's GL
  entries and returns status to `Pending` so it can be edited and re-posted.
- **Cancel** (`JournalVoucherCancel`): Requires an open `JournalVoucher` period; sets an unposted JV to `Canceled`.
- **Void** (`Admin` only): Allowed on `Posted` JVs (no period-lock check). Writes mirror reversal GL entries dated
  today and sets status to `Voided`.
