# Welcome to the Tenuously Adequate Certificate Authority Reporting System (TACARS) Wiki
This will be the manual one day.

# Quick FAQ

## Workbook?

There's a sample Azure Monitor workbook in the Workbooks folder, saved with a .json extension.

I'll be adding to this/these over time.

To use it:

1. Open the Log Analytics workspace to which you've uploaded your logs
2. Hit the Workbooks link on the left
3. Click **New Workbook** at the top
4. use the Advanced Editor (angle-brackety-looking option  <\> ) to get at the source code
5. Delete all existing source code
6. Copy and paste the contents of the JSON file (open it in Notepad or VS Code, ctrl+a, ctrl+c) into the editor window
7. Hit **Apply**
8. Optionally hit *Done Editing* and save the workbook to the LA workspace, or to a storage account. Your call.

## How much will it cost!?

If you're using AllRequests, you're getting a base64 certificate (if it was issued) plus a bunch of other things for each database entry.

If you're using IssuedCertsBasic, the certs which were actually issued successfully. If ActiveCertsBasic, the subset of issued certs which are still time-valid.

Log Analytics has an ingestion cost ($AUD4.59 for mine at time of writing - Dec 2021 in Aus East) and a distinct retention cost (>31 days at time of writing). For most less-than-a-million-certs databases, that won't be cost-prohibitive. You can look at the "Usage and Estimated Costs" blade next to the Log Analytics workspace (if dedicated) to work out what your cost basis is *likely* to be. For ~270 certs, it claims mine is $AUD0.02/mo. So through extrapolation, for 2700, $0.20, for 27,000 $2.00, and for 270,000 $20.00. Very rough numbers there.