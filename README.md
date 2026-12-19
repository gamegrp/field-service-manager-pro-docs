# Field Service Manager Pro — Documentation Website

Static documentation site for **Field Service Manager Pro** by **Nitai Studio** (Made in India), prepared for the Envato CodeCanyon review. Pure HTML5 + CSS3 + vanilla JavaScript + SVG. No build step, backend, database, API key or paid hosting.

Content comes from the product's own source documentation (User Guide, Installation Guide, Changelog, sample CSV and rendered app screenshots). No feature has been invented.

## Publish on GitHub Pages (free) — step by step

1. Sign in to GitHub and click **New repository**.
2. Name it, for example `field-service-manager-pro-docs`. Set **Public**. Do not add a README/licence (this folder already has one). Click **Create repository**.
3. On the new repository page click **uploading an existing file**.
4. Unzip the package on your computer. Open the folder `field-service-manager-pro-docs`, select **everything inside it** (all `.html` files, `README.md`, and the `assets`, `screenshots`, `sample-data` folders) and drag them into the GitHub upload area. `index.html` must be at the repository **root**, not inside a sub-folder.
5. Wait for the upload to finish, then click **Commit changes**.
6. Go to **Settings → Pages**.
7. Under **Build and deployment → Source** choose **Deploy from a branch**. Under **Branch** choose `main` and folder `/ (root)`, then **Save**.
8. Wait 1–3 minutes and refresh the Pages screen. Your site URL appears at the top:
   `https://<your-username>.github.io/<repository-name>/`
9. Open the URL and test: sidebar, search, dark mode, mobile menu, every screenshot.
10. Put that URL into your CodeCanyon item (documentation link / item description) as Envato requires.

> If the site shows a 404 right after enabling Pages, wait a few minutes and hard-refresh (Ctrl+F5). The repository must be public on the free plan.

## Replace the Settings screenshot (one placeholder remains)

Five of the six required screenshots are genuine renders of the app's UI. The project's own screenshot set has **no Settings screen**, so `screenshots/settings.png` is a clearly labelled placeholder.

1. Run the app, open **Settings** and capture the screen (phone screenshot or Android Studio emulator).
2. Rename the file to `settings.png`, ideally 1600 × 900 px (or any size; the page scales it).
3. Replace `screenshots/settings.png` in the repository (Add file → Upload files, same name, commit).
4. Do not include real customer data — use fictional sample data.

| File | Status |
|---|---|
| `screenshots/dashboard.png` | Genuine app render |
| `screenshots/job-list.png` | Genuine app render |
| `screenshots/invoice-editor.png` | Genuine app render (invoice detail screen) |
| `screenshots/scheduling-calendar.png` | Genuine app render |
| `screenshots/reports.png` | Genuine app render |
| `screenshots/settings.png` | **PLACEHOLDER — replace** |
| `screenshots/billing.png`, `customers.png`, `dashboard-dark.png` | Genuine app renders (extra) |

## Structure

```
field-service-manager-pro-docs/
├── index.html … changelog.html   (20 pages)
├── README.md
├── assets/ css/style.css · js/main.js · images/ (architecture.svg, job-status.svg, favicon.svg)
├── screenshots/
└── sample-data/customers-sample.csv
```

All links and assets use relative paths, so the site works under a project URL (`/<repo>/`) with no custom domain.

## Editing

Pages are plain HTML — edit any `.html` file in a text editor. Theme colours are CSS variables at the top of `assets/css/style.css`. The search index is embedded at the top of `assets/js/main.js`; if you add or rename sections, update that list.

Support: nitai.grp16@gmail.com — © Nitai Studio, Made in India.
