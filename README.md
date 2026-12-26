# Shift pay tracker

A simple page for logging shifts and working out hours and pay. It is one file, with nothing to install.

## Put it online

1. Create a new **public** repository on GitHub, for example `shift-pay-tracker`.
2. Choose **Add file > Upload files** and add `index.html` and `README.md`.
3. Go to **Settings > Pages**.
4. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
5. Wait a minute or two, then open `https://YOUR-USERNAME.github.io/shift-pay-tracker/`.

## Use it

**1. Year tracker** shows 2025, 2026 and 2027, month by month.
- Red columns are liabilities. Green columns are assets. Balance = red minus green.
- Slanted numbers fill in by themselves from your shifts. Type over one to change it, or clear it to go back.
- **Paste my year sheet from Excel** reads the YEAR sheet with its Liabilities and Assets columns, and fills in every month.
- Tick **Final** when a month is finished. Until then its work done is not counted in the balance.

**2. Past shifts** lists every shift. Filter by year, month, venue or status.
- **Logged** and **Estimated** shifts are counted. **Planned** shifts are not, until you press **Confirm**.

**3. Add shifts** has two ways in.
- **Fill in a form:** pick a venue and it fills in the last rate, role and break you used there.
- **Paste from Excel:** copy your rows, paste them in, check the list, then press **Add**. Shifts you already have are not added twice.

## Passcode

- You choose a passcode the first time you open the page. It is not in the code and is never saved.
- It encrypts your shifts on your device (AES-256). The app locks after 5 minutes without use.
- It cannot be reset. If you forget it, erase the device and load a backup you can still open.
- Backups are locked with the passcode you had when you saved them.

## Privacy

Shifts are saved only in your browser. They are never sent to GitHub.
**Never upload your backup file (`my-shifts.json`, `my-year-figures.json` or `shift-backup-*.json`) to a public repository.** It shows where you work and what you earn.
