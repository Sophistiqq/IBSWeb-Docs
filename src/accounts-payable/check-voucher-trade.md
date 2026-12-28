# Check Voucher — Trade

A **Trade Check Voucher (CV)** settles trade payables arising from fuel purchases, sales commissions, and hauling
freight. Open **A. Payable → Check Voucher → Trade** to create, review, and post Trade CVs.

[![Trade Check Voucher flowchart: select Hauler (unpaid DR freight), Commission (unpaid DR commission), or Supplier (posted POs and unpaid RRs), create CV as For Posting, post CV to GL, and continue to Treasury Disbursement.](images/flowchart-cv-trade.drawio.svg)](images/flowchart-cv-trade.drawio.svg)

*Select the flowchart to open it at full size.*

## Undocumented CV company classification

Whenever you choose **Undocumented** on a Trade CV (Supplier, Commission, or Hauler), IBS asks whether **another
company documents it**:

- If **No**, no extra company is required.
- If **Yes**, select the documenting company from the active **Company** master file.

Documented CVs do not require this classification.

## Three types of Trade Check Vouchers

### 1. Supplier Payment (settling Receiving Reports)

Click **New** to pay fuel suppliers against posted, unpaid Receiving Reports:

1. Select **Documented** or **Undocumented** and pick the **Supplier** (auto-fills Payee, Address, and TIN).
2. Select one or more of the supplier's posted **POs**; IBS loads their unpaid **Receiving Reports** showing PO#, RR#,
   net payable amount, and remaining balance.
3. Tick the RRs to settle and adjust amounts if paying partially.
4. **Optional — apply a Supplier Advance:** For COD/Prepaid POs where the supplier already received a posted
   [Advance to Supplier](check-voucher-nontrade.md), reference the advance CV number(s) and enter the **Applied Advance
   Amount** (cannot exceed the selected RR total or the available advance balance).
5. Enter **Old CV#**, **Transaction Date**, **Bank**, **Check No.**, **Check Date**, **Particulars**, optional
   adjustment lines, and optional attachment, then click **Create**.

### 2. Commission Payment (paying dealers / agents)

Click **Commission Payment** to pay Delivery Receipt commissions:

1. Select the document type and **Commissionee**.
2. Tick the delivered **DRs** with unpaid commission balances (partial payments are allowed).
3. Enter **Old CV#**, **Transaction Date**, **Supplier Invoice No.**, **Bank**, **Check No.**, **Check Date**, and
   **Particulars**, then click **Create**.

### 3. Hauler Payment (paying freight / transport)

Click **Hauler Payment** to pay Delivery Receipt freight charges:

1. Select the document type and **Hauler**.
2. Tick the delivered **DRs** with unpaid freight balances (partial payments are allowed).
3. Enter **Old CV#**, **Transaction Date**, **Supplier Invoice No.**, **Bank**, **Check No.**, **Check Date**, and
   **Particulars**, then click **Create**.

## Duplicate check number rules

Active CVs cannot reuse the same **Check No.** on the **same Bank Account** (the same check number on a different bank
account is allowed). A check number becomes reusable only after the earlier CV is **Canceled** or **Voided**—unposting
a draft does not free its check number.

## Posting and next step

A new Trade CV starts as **For Posting** and immediately reserves the paid amount against the selected RRs or DRs so
balances are not double-selected.

Open the CV's **Print** page and click **Post** in an open accounting period. Posting:

1. Sets status to **Posted** and marks fully covered RRs or DR commissions/freight as **Paid**.
2. Deducts any applied supplier advance against the referenced advance CV(s).
3. Posts **AP Trade / Commission / Hauling Payable** against **Cash in Bank** (and **Advances to Suppliers**, if
   applied) in the [General Ledger](../accounting-and-reports/general-ledger.md). Printed CVs also show the
   proportional Base, Input VAT, and EWT breakdown without duplicating tax already booked on the RR or DR.

Once posted, the CV moves to [Treasury Disbursement](disbursement.md) for **DCP** and **DCR** date tracking.

## Edit, Unpost, Cancel, and Void

- **Edit:** Allowed on **For Posting** CVs in an open period.
- **Unpost:** Allowed on **Posted** CVs only if the accounting period is open **and** no **DCR Date** has been set in
  Treasury Disbursement. Deletes GL rows, resets paid flags, reverts applied advances, and returns status to **For
  Posting**.
- **Cancel:** Cancels a **For Posting** CV and restores linked RR/DR unpaid balances.
- **Void** (Admin only): Reverses GL rows dated today, restores linked RR/DR balances, reverts applied advances, and
  sets status to **Voided**.
