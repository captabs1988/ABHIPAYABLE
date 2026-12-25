# Shift pay tracker

A simple page for logging shifts and working out hours and pay. It is one file, with nothing to install.

## Put it online

1. Create a new **public** repository on GitHub, for example `shift-pay-tracker`.
2. Choose **Add file > Upload files** and add `index.html` and `README.md`.
3. Go to **Settings > Pages**.
4. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
5. Wait a minute or two, then open `https://YOUR-USERNAME.github.io/shift-pay-tracker/`.

## Use it

- **Add a shift:** pick a venue and it fills in the last rate, role and break you used there.
- **Night shifts:** if the finish is earlier than the start, it counts as the next day.
- **Planned shifts:** they show as a dashed bar and are not counted until you press **Confirm**.
- **Copy for sheet:** copies the shifts in the list, ready to paste into column A of a spreadsheet.
- **Save backup / Load backup:** moves your shifts between devices.

## Passcode

- You choose a passcode the first time you open the page. It is not in the code and is never saved.
- It encrypts your shifts on your device (AES-256). The app locks after 5 minutes without use.
- It cannot be reset. If you forget it, erase the device and load a backup you can still open.
- Backups are locked with the passcode you had when you saved them.

## Privacy

Shifts are saved only in your browser. They are never sent to GitHub.
**Never upload your backup file (`my-shifts.json` or `shift-backup-*.json`) to a public repository.** It shows where you work and what you earn.
