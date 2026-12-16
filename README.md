# Income and Expense Record

A free, offline cash book and debtor tracker (amounts in Papua New Guinea kina).
It is a Progressive Web App: install it once and it opens with no internet.

## What it does
- Password lock (set on first open).
- Cash book: income and expenses with a running balance.
- Debtors: loans, payments, overdue status and follow-up dates.
- Backup: download and restore all data as a file.

## Use it
Open the live page once while online, then install it:
- **Android (Chrome):** menu, then "Install app" or "Add to Home screen".
- **iPhone (Safari):** Share, then "Add to Home Screen".
- **Windows or Mac (Chrome or Edge):** click the install icon in the address bar.

After that it works with no signal.

## Publish with GitHub Pages
1. Open the repository on GitHub, then Settings, then Pages.
2. Under "Build and deployment", choose "Deploy from a branch".
3. Pick the `main` branch and the folder that holds `index.html`, then Save.
4. After a minute the page is live at `https://<your-username>.github.io/<repository>/...`.

## Changing the app
Edit `index.html`. Then open `sw.js` and change `VERSION` (for example `v1` to `v2`)
so installed copies download the new version.

## Your data
Records are saved only inside the browser on each device (localStorage). They are not
uploaded anywhere. Use "Download backup" now and then. The password is a simple lock,
not strong security: someone with access to the device can still read the saved data.
