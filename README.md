# SalaryFlow

SalaryFlow is a GitHub-hosted progressive web app for tracking salary, wallet, bank savings, and expenses.

## Data and cross-device use

Entries continue to be stored locally in the browser, so the existing `sf_v3` data is preserved. Open **Save → Open spreadsheet** to see every entry in one table. Use **Export backup** to save a JSON backup in Google Drive, iCloud, OneDrive, or another cloud folder, then use **Import backup** on another device. Importing replaces the selected device's local copy only after confirmation.

The **Savings** screen derives the saved total from remaining salary, wallet balance, and bank balance, lets you set a target, shows the amount remaining, and estimates the number of months to reach the target from the recent saving and expense pattern. The PWA shortcut named **Savings widget** opens the compact `#widget` view, which can be installed as a separate app window where the platform supports PWA shortcuts.