<p align="center"><img src="icon-192.png" width="96" alt="Packing icon"></p>

<h1 align="center">Packing</h1>

<p align="center"><b>A simple counter app for parachute riggers and packers.</b><br>
Version 2.3.1 · works offline · Italian &amp; English</p>

Packing helps you keep track of how many parachutes you pack, for whom, and how much each client owes you — right from your phone, even without an internet connection.

👉 **Open the app:** https://filippo-cloud1.github.io/Packing/

<p align="center">
  <img src="docs/count.png" width="250" alt="Count: today's clients with a +1 button each">
  <img src="docs/money.png" width="250" alt="Money: what you are owed, client by client">
  <img src="docs/calendar.png" width="250" alt="Calendar: working days and packs per day">
</p>
<p align="center"><sub>Count · Money · Calendar (sample data)</sub></p>

---

## Features

- **Daily counter** – Start each day empty, add the clients you're packing for, and tap their tile to count +1 pack. Made a mistake? Tap − to undo.
- **Day log** – Every pack of the day with its time, client and price, newest first; delete a single pack with ×.
- **Who owes you, while you count** – An «Owes €…» badge on each client's tile, and on the Clients page a line with packs, average price and balance.
- **Earnings at a glance** – See today's packs and earnings, with a default price per pack (e.g. €6) and custom prices per client or per single pack.
- **Money page** – What you're owed, payments and tips, plus collapsible summaries: totals per client by day, week, month or all time, with arrows to browse past periods, plus a monthly earnings chart.
- **Client ranking** – A podium of your top clients by earnings; tap a client to see packs, working days, average per day, amount owed and trend vs the previous period.
- **Payments & clients owing** – Record payments with method (cash, bank transfer, PayPal, etc.) and date, correct the date later, and instantly see who still owes you money.
- **Client account** – Send one client their own account on WhatsApp or any other app: packs day by day, payments received and what is left to pay, with no other names or private notes.
- **Tips** – Extra money is tracked separately as tips, with monthly, yearly and total counters.
- **Calendar** – Mark your working days, add notes, and send them to Google Calendar or any phone calendar (.ics).
- **Finished clients** – Move clients who are done jumping to the bottom of the day with one tap (automatic when they pay in full).
- **Archive** – Put away clients you no longer pack for: their packs and payments stay in your earnings, and you can bring them back anytime.
- **Notes** – Permanent notes per client (canopy, preferences, agreements), shown on their band while you pack.
- **Italian & English** – Switch language anytime in Settings; dates and currency follow the chosen language.
- **Atmospheres** – Five styles to choose from: Sunset («Tramonto»), Starry sky, Forest, Ink and Rosa, each with its own colours, light and dark theme, small drawings and an end-of-day celebration when all clients are done.
- **Weekend celebration** – Close every client from Friday to Sunday and the celebration gets richer, with a count of full weekends in a row; a small star marks those Sundays in the Calendar.
- **Settings** – Your name, default price, payment methods, atmosphere, light/dark theme, vibration, double-tap protection and backup reminders.
- **Backup & restore** – Send a backup file to yourself by email or save it to Drive, and restore it on a new phone.

## Install on your phone

No app store needed.

- **Android:** open the link above in **Chrome** → menu ⋮ → **Install app** (or *Add to Home screen*).
- **iPhone:** open the link in **Safari** → Share button → **Add to Home Screen**.

The app then opens full screen like a normal app and works offline.

## Privacy

All data (clients, packs, payments, notes) is stored **only on your device**. Nothing is sent to a server, and no account is required. Each person who installs the app has their own separate data.

Because data lives on the phone, remember to make a backup from **Settings → Send backup** from time to time.

## Updates

When a new version is published here, the app updates itself the next time you open it with an internet connection. The current version is shown at the bottom of the Settings page.

## Versions

| Version | Date | What changed |
|---|---|---|
| **2.3.1** | 22 Dec 2026 | Launch screen and phone navigation bar in the app's cream instead of light blue |
| 2.3 | 22 Dec 2026 | One client’s account to send on WhatsApp; arrows in Totals for past weeks and months; payment date can be chosen and corrected |
| 2.2.3 | 21 Dec 2026 | Clients with history are archived instead of deleted, so past earnings never change; an advance no longer marks the client as finished; no more lost taps after editing a price; reopened days keep the weekend star; lower cards on the Count page |
| 2.2.2 | 3 Dec 2026 | App open in two windows no longer loses packs; weekend streaks survive a restore; «Undo» on the «Settled» message; «1.000» means one thousand; faster with years of data; better screen-reader and keyboard support |
| 2.2.1 | 30 Nov 2026 | Safer restore (undo within 7 days), no more blank screen on startup, damaged backups repaired; lighter Count header, client shortcuts, clearer Money and Clients pages |
| 2.2 «Festa del weekend» | 29 Nov 2026 | Bigger celebration when every client is closed Friday to Sunday, weekend streaks, star on full weekends in the Calendar; smooth light launch |
| 2.1.1 | 29 Nov 2026 | Header, speech bubbles and card labels fixed on narrow phones |
| 2.1 «Atmosfere» | 28 Nov 2026 | Five styles (Tramonto, Starry sky, Forest, Ink, Rosa) in light and dark, with drawings and an end-of-day celebration; fonts stored offline |
| 2.0 «Tramonto» | 27 Nov 2026 | New warm look, Money tab, day log, quick +1, new watercolour icon |
| 1.10 | 26 Nov 2026 | Light-theme contrast, safer tile buttons, offline fonts |

Earlier versions (October 2026) were uploaded by hand and have no notes.

## Tech

A lightweight Progressive Web App (PWA): a single HTML file with plain JavaScript and CSS, a web app manifest and a service worker for offline use. Hosted for free on GitHub Pages.
