# Treasury Disbursement

**Disbursement** is Treasury's check-tracking screen for all **posted payment and advance Check Vouchers**—covering
Trade CVs (Supplier, Commission, Hauler), Non-Trade Payment CVs, and Employee/Supplier Advance CVs. Non-Trade Invoice
CVs are excluded from the list because they inherit dates automatically from the payment CV that settles them.

[![Disbursement check-tracking flowchart: Posted Trade and Non-Trade Payment/Advance CVs record DCP Date (Cash Position) first, then DCR Date (Cleared/Released, must be on or after DCP Date, locking the CV from Unpost).](images/flowchart-disbursement.drawio.svg)](images/flowchart-disbursement.drawio.svg)

*Select the flowchart to open it at full size.*

## Open and filter the Disbursement queue

Open **Treasury → Disbursement**. Each row displays the CV number, check number, payee, amount, **DCP Date**, and
**DCR Date**. Use the status filters (**All**, **With DCP Date**, **With DCR Date**, or **Without Dates**) to see which
checks still need tracking.

## Record DCP Date and DCR Date (order matters)

Disbursement records two dates in strict sequence:

| Step | Action | Rule |
|---|---|---|
| **Step 1** | **Set DCP Date**<br>(Cash Position) | Must be recorded first.<br>Changing or clearing the DCP Date automatically clears any existing DCR Date. |
| **Step 2** | **Set DCR Date**<br>(Cleared / Released) | Cannot be set before DCP Date exists.<br>Must be on or after the DCP Date. |

## Automatic effects of DCP and DCR dates

- **Cascades to connected Non-Trade Invoices:** Updating DCP or DCR on a Non-Trade Payment CV automatically copies the
  same dates onto every connected posted Non-Trade or Payroll Invoice. Treasury only enters the dates once.
- **Locks the CV against Unpost:** Once a **DCR Date** is set on a Trade or Non-Trade Payment/Advance CV, unposting
  that CV is blocked until Finance clears the DCR Date first.
- **Drives Cleared Disbursement reporting:** The Cleared Disbursement report filters posted checks by their **DCR
  Date**.
- **No GL impact:** Recording DCP or DCR dates writes no General Ledger entries.
