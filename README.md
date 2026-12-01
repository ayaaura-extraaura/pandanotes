# PandaNotes

Mobile web app (CMPT 622 HCI project, Fall 2026) that lets university students capture coursework items quickly and find them again.

Open `index.html` on a phone (or add it to the Home Screen). Six screens: Home, Quick Capture start, Quick Capture form, Capture result, Item details, Library.

- New case: edit the block marked `EDIT HERE FOR A NEW CASE` at the top of `index.html` and reload.
- Address options: `?today=YYYY-MM-DD` (fixed date), `?reset` (start again from the data block), `?empty` (first use), `#add` (open the form directly).
- Data is kept on the device (localStorage). Works offline after the first visit.
