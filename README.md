# Five Laser Cut — Sales Standing Dashboard (web)

Auto-updating director dashboard for **FIVE LASER CUT METAL TECHNOLOGY PVT. LTD.**
Hosted on GitHub Pages so it stays live on the director's cabin screen and on mobile from anywhere.

**Live URL:** https://nikhil9530.github.io/FiveLaserSales/ *(update this after Pages is enabled)*

---

## What's in this repo

| File | What it is | Touch it? |
|------|------------|-----------|
| `index.html` | The dashboard itself (single file, no install). | Only when features change |
| `latest.xlsx` | **The daily sales sheet.** This is the one you replace every day. | ✅ Daily |
| `xlsx.full.min.js` | Excel-reading library used by the dashboard. | Never |

The dashboard reads **sheet 2 (`Summary 1`)** and **sheet 3 (`MAIN FILE`)** of `latest.xlsx`. Sheet 1 is ignored. Keep the sheet layout the same each day.

---

## Daily routine (30 seconds)

1. Build/save today's sales plan in Excel as usual.
2. **Save a copy named exactly `latest.xlsx`** (all lowercase).
3. Open this repo on GitHub → **Add file → Upload files**.
4. Drag in `latest.xlsx` (it replaces the old one) → **Commit changes**.
5. The cabin screen and any open phone refresh themselves within ~1 minute.

That's it — no need to touch `index.html` or the JS.

---

## How the auto-update works

- On open, the dashboard fetches `latest.xlsx` and renders it.
- It re-checks **every 10 minutes** and whenever the screen is re-focused, so a screen left on in the cabin stays current on its own.
- It skips re-loading if the file hasn't changed (ETag/Last-Modified).
- The **"Auto:"** chip in the header shows the last check time.
- **Manual fallback:** the **⬆ Upload Sales Plan** button still works if you ever want to load a file by hand (this is also how it runs when you just double-click `index.html` locally — auto-fetch only works when served over the web).

---

## Dashboard tabs

- **Executive Summary** — order book value, sold to date, production, pending, asking rate; customer & owner charts; risk flags.
- **📈 Sales Forecast** — month-end projection from the current daily sales pace vs plan, per-customer forecast, expected dispatch by delivery week.
- **🏆 Top Value Items** — top 10 highest-value parts (filter by customer) + each customer's single biggest item.
- **Customer Standing** — the real numbers per customer (sortable/searchable).
- **By Owner** — accountability per responsible person.
- **Order Detail** — every line item, filterable.
- **Delivery Schedule** — overdue, due-this-week, dispatch value at risk, material shortages.

---

## One-time setup (already done once)

1. Create the repo (e.g. `FiveLaserSales`) and upload these 3 files.
2. **Settings → Pages → Deploy from branch → `main` → `/root` → Save.**
3. Wait a few minutes, then open the live URL and paste it at the top of this README.

---

*Data is read straight from the uploaded Excel in the browser — nothing is sent to any server. Re-upload `latest.xlsx` daily to refresh.*
