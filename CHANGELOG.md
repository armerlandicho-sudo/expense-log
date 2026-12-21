# Expense log versions

Each version is a commit on `main`. To see or restore one, open the commit link.

| Version | Date | Commit | What changed |
|---|---|---|---|
| 2.13.1 | 21 Dec 2026 | see next commit | Payment method colours now come from your workbook (the Ledger's Payment method colours), so no account or people names are kept in the app's code. Colours show after the app next loads or saves the workbook |
| 2.13.0 | 21 Dec 2026 | see next commit | Days stand apart: History (on this phone and in workbook) shows each day under a bold date heading with its own card. Payment methods are colour-coded everywhere they show (History, Summary day items, Add's Paid with chips, Filter): each in its own colour. Transfers colour their From and To accounts the same way |
| 2.12.1 | 21 Dec 2026 | see next commit | Saved workbooks no longer contain empty folder entries (xl/, xl/worksheets/) in the zip |
| 2.12.0 | 21 Dec 2026 | see next commit | Works with workbook v9.0.0 (newest on top): new rows go in at the top of Ledger, Transfers, Income and OT Log, above older rows (a late entry goes in at its date), and each sheet's Excel table grows or shrinks with the rows added or deleted. Older workbooks (oldest first) work as before |
| 2.11.1 | 21 Dec 2026 | see next commit | History > In workbook: swipe a row right to delete it on the next save (Undo); swipe a marked row again to keep it. Long pop-up messages now wrap instead of running off the screen |
| 2.11.0 | 20 Dec 2026 | see next commit | Deleting an entry that is already in the workbook now removes its row on the next save (Ledger, Transfers, OT Log; a pay entry sets its Income row back to Expected). Editing a saved entry replaces its row. History > In workbook has "Delete this row" for rows already removed from the app. The Export page lists the rows it will remove |
| 2.10.0 | 17 Dec 2026 | see next commit | Accounts > Lend and loan: live balance per person (same rule as Summary B38:E47), including entries not exported yet; tap a person for the entries behind it; flags "their share" with no person since 1 Dec |
| 2.9.0 | 15 Dec 2026 | see next commit | The workbook in Google Drive stays locked (Drive read-only), so Google Sheets or any other app can only view it. Each app save unlocks, writes and locks it again. "Unlock to edit" for Excel; it relocks on the next save or after 6 hours |
| 2.8.1 | 15 Dec 2026 | see next commit | Export in plain words: "Your workbook" shows the file name and where it is (Google Drive › Expense log, last saved); "Where is my file?" explains Drive vs the laptop EXPENSES folder; shorter messages; clearer button names |
| 2.8.0 | 15 Dec 2026 | see next commit | Export > Google Drive: "Change the file in Google Drive" picks a workbook from the phone and replaces the Drive file with it (same file, renamed if needed; Drive keeps the old one under Manage versions) |
| 2.7.1 | 15 Dec 2026 | see next commit | Export: "Save to Drive + download a copy" saves to Google Drive and downloads the same file to the phone (or just downloads the Drive copy if nothing is new) |
| 2.7.0 | 15 Dec 2026 | see next commit | Export rearranged around Google Drive: once your workbook is in Drive, one "Save to Google Drive" button gets the latest copy, adds your entries and saves it back. First time: pick the file, then Save to Google Drive. The phone-file and Downloads route moved under "Use a file on this phone instead" |
| 2.6.2 | 15 Dec 2026 | see next commit | Version number always shows next to the page title on every screen |
| 2.6.1 | 15 Dec 2026 | see next commit | Tab bar always shows: the app is pinned to the visible screen (it could start too tall right after an update and push the tabs off the bottom) |
| 2.6.0 | 15 Dec 2026 | see next commit | Google Drive: put the workbook in Drive once, then Export loads the latest copy and saves back over the same file (no Downloads). Uses the newer copy if it changed in Drive; also overwrites one backup of your entries there |
| 2.5.1 | 15 Dec 2026 | see next commit | Exported file keeps its real name (drops Chrome's " (3)" copy number). If Chrome refuses to share an Excel file, the Share button is hidden from then on and the file goes to Downloads with clear steps |
| 2.5.0 | 14 Dec 2026 | see next commit | History > In workbook: see and edit Ledger, Transfers, Income and OT Log rows (written to the same row on export; formula cells untouched; refuses if the row changed in Excel). Scan a receipt photo (offline after first use) or paste/share a bank, GCash or Maya message to fill an expense. Budget rollover, fixed vs flexible spending, savings goals, net worth history |
| 2.4.0 | 14 Dec 2026 | see next commit | Summary > Drove to work: days with office parking (LKG in Description or Remarks), office parking cost, days per month and for the year; plain "Parking" ₱200 with no place noted shows in amber as likely |
| 2.3.1 | 14 Dec 2026 | see next commit | The app now updates itself: when a new version is out it reloads on open (or tells you, if you are mid-entry), so old screens don't linger |
| 2.3.0 | 14 Dec 2026 | see next commit | Filters on History and Summary; chart axis, labels and averages; pay coming in; workbook headline numbers (money this month, safe to spend, year so far with month bars, debt outlook, people). Tidied into groups: Summary = this month + drill-downs (Where it went, Each day, Budget, Year); Accounts = net position, balances, checks; Plan = what is coming (pay, bills, due dates, debt). Paid-card false alert fixed |
| 2.2.1 | 14 Dec 2026 | see next commit | Needs attention moved from the top of Summary into a bell drop-down panel in the header |
| 2.2.0 | 14 Dec 2026 | see next commit | Swipe left = log again today; History search; + − × ÷ in the amount box; Summary "Where it went" (categories, Needs vs Wants); home-screen shortcuts; light vibration; optional PIN lock |
| 2.1.1 | 14 Dec 2026 | see next commit | Swipe to delete starts sooner, needs less distance (35%), and a quick flick also deletes |
| 2.1.0 | 14 Dec 2026 | see next commit | Needs attention card (bills due/overdue, card due within 2 days, bank mismatch, below-zero account, over budget) with red marks only on those; month chips on Summary and History; tap a day for its items with ‹ › stepping; swipe right on an entry to delete with Undo; one corner-radius scale |
| 2.0.0 | 14 Dec 2026 | d69e894 + this commit | Apple-style redesign; Summary tab with day-by-day spending; sub-pages with Back; headline numbers in tiles; Export button in the header |
| 1.1.2 | 14 Dec 2026 | eb460e6 | Phone Back button closes the open item, then returns to Add, instead of leaving the app |
| 1.1.1 | 13 Dec 2026 | 22a130f | Share to OneDrive: prepare first, share on the next tap, Downloads fallback |
| 1.1.0 | 13 Dec 2026 | b539fbb | Bank balance check, card statement check, Plan tab |
| 1.0.0 | 13 Dec 2026 | 0a8755f | OT Log entries and live Accounts tab |
