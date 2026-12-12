# Cost Estimator · SHRINAAMSUKLHAI COMPANY

An offline cost estimator and invoice app that runs on **iPhone, Android and Windows**, with no account and no internet needed after the first visit.

**Open the app:** https://avni-rana.github.io/cost-estimator/

## What it does

- **Several goods on one invoice**: each item has its own description (e.g. SUKLHAI), weights in kg and rate per kg
- Instant calculation:
  - **Gross Commodity Cost** = Σ (quantity × rate) for every item
  - **Commission (Aadat on sale)** = 8% of Gross Commodity Cost, rounded to the nearest rupee (adjustable)
  - **Cost to Labour (KV Majdori)** = number of weights × ₹7 (adjustable)
  - **Total Amount** = Gross Commodity Cost + Commission + Cost to Labour
- **Consignee (Ship to)** and **Buyer (Bill to)** for every entry
- **Previous and Current Balance**: the buyer's last balance is filled in automatically
- **Printed invoice** on A4 in the standard invoice format, with the weights listed beside each item
- **Invoice numbers** that count up automatically (e.g. SSC/26-27/475, then 476)
- **Records by date or by consignee**, with summaries, a printable report and copy-to-Excel
- Delete single entries, selected entries, or **select all** and delete in one go
- Welcome screen on launch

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
| `index.html` | The whole app: screens, calculations, records and invoice printing |
| `manifest.json` | App name, colours and icon used when installing |
| `sw.js` | Service worker: stores the app on the device for offline use |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |

## Built with

Plain HTML, CSS and JavaScript, with no frameworks and no external libraries. Started as a small Python script and turned into a Progressive Web App (PWA).
