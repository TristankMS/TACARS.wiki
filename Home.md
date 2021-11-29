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