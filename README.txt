REPAIRHUB V1 — SCHOOL PROJECT DEMO

FILES
- index.html: Main responsive web app
- manifest.webmanifest: Installable web app metadata
- sw.js: Offline app-shell cache (requires HTTPS hosting)
- icon.svg: App icon

RUN LOCALLY
1. Extract the ZIP.
2. Open index.html in a modern browser.
   Core features work locally. Service-worker offline installation requires HTTPS hosting.

PUBLISH WITH GITHUB PAGES
1. Create a PUBLIC GitHub repository.
2. Upload the five files in this folder directly to the repository root.
3. Open Settings > Pages.
4. Under Build and deployment choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish the site.

FEATURES
- Dashboard counters
- Create repair requests with unique IDs
- Search and filter repair records
- Update request status: Pending, In Progress, Ready, Collected
- Track a repair by request ID
- Export records to CSV
- Responsive layout for desktop and mobile
- Local browser storage and offline app-shell support

IMPORTANT LIMITATIONS
This is a front-end prototype. Records are saved only in the current browser/device and are not synced between users or devices. There are no accounts, cloud database, payments, or real SMS/email notifications. Example service prices and sample repair records are fictional demonstration data. Clear browser site data and locally stored records may be lost.
