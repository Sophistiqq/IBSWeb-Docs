# Treasury Disbursement

**Disbursement** is Treasury's check-tracking screen for all **posted payment and advance Check Vouchers**—covering
Trade CVs (Supplier, Commission, Hauler), Non-Trade Payment CVs, and Employee/Supplier Advance CVs. Non-Trade Invoice
CVs are excluded from the list because they are tracked automatically through the payment CV that settles them.

[![Disbursement check-tracking flowchart: Posted Trade and Non-Trade Payment/Advance CVs record DCP Date first, then DCR Date (must be on or after DCP Date) to complete tracking.](images/flowchart-disbursement.png)](images/flowchart-disbursement.png)

*Select the flowchart to open it at full size. Note: In IBSWeb terminology, **DCP** tracks Cash Position and **DCR** tracks check clearing/release (`DCR Date ≥ DCP Date`).*

## Open and filter the Disbursement queue

Open **Treasury → Disbursement**. Each row shows the CV number, check number, payee, amount, **DCP Date**, and **DCR
Date**.

Use the status filters to focus on pending work:

- **All:** Every posted non-invoicing Check Voucher.
- **With DCP / Without DCP:** Track checks with or without a Cash Position date.
- **With DCR / Without DCR:** Track checks that have or have not reached clearing/release completion.

## Record DCP Date and DCR Date (order matters)

Disbursement tracks two dates in strict sequence:

1. **Step 1 — Set DCP Date** (`DisbursementUpdateDcpDate` policy):
   - Click **Set DCP Date** on the CV row and enter the **DCP (Cash Position)** date.
   - **Important side effect:** Setting, changing, or clearing the DCP Date **automatically clears any existing DCR
     Date** on that CV (so DCR must be re-entered if DCP changes).
2. **Step 2 — Set DCR Date** (`DisbursementUpdateDcrDate` policy):
   - Click **Set DCR Date** and enter the **DCR** date.
   - **Two validation rules:**
     1. DCR Date **cannot be set** unless a DCP Date already exists (`"Cannot update DCR date because DCP date is not
        set."`).
     2. DCR Date **cannot be earlier than** the DCP Date (`"DCR date cannot be earlier than DCP date."`).

## Automatic effects of DCP and DCR dates

- **Cascades to connected Non-Trade Invoices:** When a Non-Trade Payment CV settles one or more posted Non-Trade or
  Payroll Invoices, updating DCP or DCR on the payment CV **automatically copies the same DCP and DCR dates to every
  connected posted invoice** (and clears their DCR dates if DCP is changed). Treasury only needs to update the payment
  CV once.
- **Locks the CV against Unpost:** Once a **DCR Date** is recorded on a Trade CV or Non-Trade Payment/Advance CV,
  **Unposting that CV is blocked** until Finance/Treasury clears the DCR Date first.
- **Powers reporting:** The **Cleared Disbursement** report under **Report → A. Payable** filters posted non-invoicing
  CVs by their `DCR Date` range.
- **No GL impact:** Updating DCP or DCR writes no General Ledger entries, and period-lock enforcement on DCP/DCR date
  updates is currently inactive.

Every action on DCP and DCR writes a **Filpride Audit Trail** record including the count of connected invoices updated.
