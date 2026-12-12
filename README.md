# Cost Estimator

A simple, offline cost estimator app that runs on **iPhone, Android and Windows**, with no account and no internet needed after the first visit.

**Open the app:** https://avni-rana.github.io/cost-estimator/

## What it does

- Enter a list of weights and a rate
- Instantly calculates:
  - **Total cost** = total weight × rate
  - **Commission** = 8% of total cost (adjustable)
  - **Labour** = number of weights × ₹7 (adjustable)
- **Save entries** with an optional name or note
- **Records by date**, with a daily summary of all entries
- **All-dates view** with a grand total
- Delete single entries, selected entries, or **select all** and delete in one go
- Copy records as a table to paste into Excel

## Install it as an app

**iPhone:** Open the link above in **Safari**, tap **Share → Add to Home Screen**.
**Windows:** Open the link in **Edge or Chrome**, click the **Install app** icon in the address bar.

After the first visit, the app works fully offline.

## Privacy

All records are stored **only on your own device**, in the browser's built-in database (IndexedDB).
Nothing is uploaded or shared. Each device keeps its own records.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: screens, calculations and record storage |
| `manifest.json` | App name, colours and icon used when installing |
| `sw.js` | Service worker: stores the app on the device for offline use |
| `icon-192.png`, `icon-512.png` | App icons |

## Built with

Plain HTML, CSS and JavaScript, with no frameworks and no external libraries. Started as a small Python script and turned into a Progressive Web App (PWA).
