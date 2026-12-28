# Check Voucher — Trade

A **Trade Check Voucher (CV)** settles trade payables arising from fuel purchases, sales commissions, and hauling
freight. Open **A. Payable → Check Voucher → Trade** to create, review, and post Trade CVs (`CV0000000001` documented /
`CVU000000001` undocumented).

[![Trade Check Voucher flowchart: select Hauler (unpaid DR freight), Commission (unpaid DR commission), or Supplier (posted POs and unpaid RRs), create CV as For Posting, post CV to GL, and continue to Treasury Disbursement.](images/flowchart-cv-trade.drawio.svg)](images/flowchart-cv-trade.drawio.svg)

*Select the flowchart to open it at full size.*

## Undocumented CV company classification

Whenever you choose **Undocumented** on a Trade CV (Supplier, Commission, or Hauler), IBSWeb asks whether **another
company documents it**:

- If **No**, no extra company is required.
- If **Yes**, select the documenting company from active records in the **Company** master file. (When editing an older
  CV whose saved company was later deactivated, IBSWeb retains it as a historical selection.)

Documented CVs do not ask for this classification.

## Three types of Trade Check Vouchers

### 1. Supplier Payment (settling Receiving Reports)

Click **New** (`CheckVoucherTradeCreate` policy) to pay fuel suppliers against posted, unpaid Receiving Reports:

1. Select **Type** (Documented or Undocumented) and **Supplier** (auto-fills Payee, Address, and TIN).
2. Select one or more of the supplier's posted **POs**; IBSWeb loads their unpaid **Receiving Reports** showing PO#,
   RR#, amount net of withholding, and remaining balance (defaulted to full balance).
3. Tick the RRs to settle and adjust payment amounts if making a partial payment.
4. **Optional — apply a Supplier Advance:** For COD/Prepaid POs where the supplier already received a posted
   [Advance to Supplier](check-voucher-nontrade.md), reference the advance CV number(s) and enter the **Applied Advance
   Amount**. The applied advance cannot exceed either the selected RR total or the referenced advance CV(s)' available
   remaining balance.
5. Enter **Old CV#**, **Transaction Date**, **Bank**, **Check No.**, **Check Date**, **Particulars**, optional manual
   adjustment lines (excluding system-reserved AP/Cash/Advance accounts), and optional file attachment.
6. Click **Create**.

### 2. Commission Payment (paying dealers / agents)

Click **Commission Payment** (`CheckVoucherTradeCreateCommissionPayment` policy) to pay Delivery Receipt commissions:

1. Select **Type** and **Supplier** (the commissionee).
2. Tick the delivered **DRs** with unpaid commission balances and adjust payment amounts if paying partially.
3. Enter **Old CV#**, **Transaction Date**, **Supplier Invoice No.**, **Bank**, **Check No.**, **Check Date**, and
   **Particulars**, then click **Create**.

### 3. Hauler Payment (paying freight / transport)

Click **Hauler Payment** (`CheckVoucherTradeCreateHaulerPayment` policy) to pay Delivery Receipt freight charges:

1. Select **Type** and **Supplier** (the hauler).
2. Tick the delivered **DRs** with unpaid freight balances and adjust payment amounts if paying partially.
3. Enter **Old CV#**, **Transaction Date**, **Supplier Invoice No.**, **Bank**, **Check No.**, **Check Date**, and
   **Particulars**, then click **Create**.

## Duplicate check number rules

- Active CVs (not canceled or voided) **cannot reuse the same Check No. on the same Bank Account**. The same check
  number on a *different* bank account is allowed.
- A check number becomes reusable only after the earlier CV is **Canceled** or **Voided** (an unposted draft still
  holds its check number).
- On server-side creation, check numbers containing `DM` bypass the server duplicate check (used for debit-memo bank
  references), though the form's live check-number lookup still warns on matching active check numbers.

## Posting and General Ledger entries

A newly created Trade CV starts as **For Posting**, and immediately increments the linked RR's `AmountPaid` (or DR's
`CommissionAmountPaid` / `FreightAmountPaid`) so the same balance is not double-selected in another draft.

Open the CV's **Print** page and click **Post** (`CheckVoucherTradePost` policy) while the `CheckVoucher` period is
open. Posting:

1. Sets status to **Posted**.
2. Marks settled RRs as `IsPaid = true` (when `AmountPaid ≥ NetOfEwt`) or DRs as `IsCommissionPaid` /
   `IsFreightPaid = true`.
3. Deducts any applied supplier advance across the referenced advance CV(s) in FIFO order.
4. Writes **General Ledger** entries (`ModuleType = Disbursement`):
   - **Dr** AP Trade (`201010100`), AP Commission Payable (`201010200`), or AP Hauling Payable (`201010300`) with
     supplier sub-account
   - **Dr / Cr** any manual adjustment accounts entered
   - **Cr** Advances to Supplier (`101060100`, supplier sub-account) if an advance was applied
   - **Cr** Cash in Bank (`101010100`, bank account sub-account) for `CheckAmount`

*Print breakdown vs. GL:* Trade CVs also store proportional display lines (Base, Input VAT, EWT) so the **printed** CV
shows the full tax breakdown even on partial payments—without duplicating VAT or EWT that were already posted on the
original RR or DR.

*Special payee note:* Any Check Voucher whose supplier/payee name begins with `MNVP` posts and updates paid flags
normally but intentionally skips writing General Ledger rows.

Once posted, the CV moves to [Treasury Disbursement](disbursement.md) for **DCP** and **DCR** date tracking.

## Edit, Unpost, Cancel, and Void

- **Edit** (`CheckVoucherTradeEdit`, `EditCommissionPayment`, `EditHaulerPayment`): Allowed on `For Posting` CVs in an
  open period; recalculates linked RR/DR paid amounts.
- **Unpost** (`CheckVoucherTradeUnpost`): Allowed on `Posted` CVs **only if** the `CheckVoucher` period is open **and**
  the CV has **no DCR Date** set in Treasury Disbursement. Deletes GL rows, resets `IsPaid` flags, reverts applied
  advances in LIFO order, and returns status to `For Posting`.
- **Cancel** (`CheckVoucherTradeCancel`): Cancels a `For Posting` CV and decrements `AmountPaid` back off the linked
  RRs or DRs.
- **Void** (`Admin` only): Allowed on `Posted` CVs (even in a closed period). Reverses GL rows dated today, decrements
  linked RR/DR `AmountPaid` and `IsPaid` flags, reverts applied advances, and sets status to `Voided`.
