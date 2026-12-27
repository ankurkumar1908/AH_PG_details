# PG / Hostel Rent Manager

## Files
- `index.html`: complete frontend (HTML, CSS and JavaScript in one file)
- `Code.gs`: Google Apps Script backend and automatic database setup

## Setup
1. Create a Google Sheet to act as the database.
2. Open **Extensions → Apps Script**.
3. Create/replace the script file with the contents of `Code.gs`.
4. Add an HTML file named exactly `index` and paste `index.html`.
5. Save, then run `setupDatabase` once from the Apps Script editor and authorize access.
   The three sheets `Students`, `RentEntries`, and `Payments` are created automatically.
6. Deploy → New deployment → Web app. Set **Execute as: Me**. Choose the access level appropriate for your use, then deploy and open the web app URL.

## Features
- Monthly dashboard with rent due, collected, outstanding, deposits, and other payments
- Student records with room, rent, joining date, status, and security deposit balance fields
- Monthly rent entries (one entry per student per month)
- Payment history with rent, security deposit, and other payment types
- Browser print dialog for printing or saving the current dashboard as PDF
- Full spreadsheet Excel (.xlsx) export

## Notes
- The app is intended as a simple PG/hostel rent register. Use a separate Google account or restrict deployment access if the sheet contains personal information.
- The `Payments` sheet is the transaction ledger. Security-deposit payments are also added to the student's `depositPaid` total.
- To print the full app, use the browser print command. For a clean monthly report, open Dashboard and print.
- Do not rename or reorder the database sheet headers after setup.
