# Community Awareness — Lagos Waste Collection Issues (LAWMA/PSP)

A simple static awareness website about irregular/non-collection of waste in Lagos (e.g. Mushin and other areas), with reported resident complaints, health/environment risks, guidance on reporting, and links to social discussions.

**Published by:** TechHaven Global Service

## Live site (GitHub Pages)

- **URL:** https://obakam.github.io/Community-Awareness/

If the page does not load yet, ensure GitHub Pages is enabled in the repository settings (Settings → Pages → Deploy from branch `main`, folder `/ (root)`).

## Project structure

```
waste-awareness-site/
├── index.html
├── styles.css
└── README.md
```

## Run locally (localhost)

This is a static site (HTML/CSS/JS only). No build step is required.

### Requirements

- A modern web browser (Chrome, Edge, Firefox, etc.)
- One of the following to serve files locally (recommended so links/scripts behave like a real site):
  - **Python 3** (common on many systems), or
  - **Node.js** (optional; provides `npx serve`)

> Opening `index.html` directly by double-clicking can work for basic viewing, but using a local server is better (and avoids some browser restrictions).

### Option A — Python (recommended)

From the project folder (`waste-awareness-site`):

**Windows (PowerShell / CMD):**
```bash
cd "D:\Documents\PROPOSAL\PROPOSAL TO COMMERCE RECHARGABLE BULB IN NIGERIA\PROPOSAL_TO_COMMUNITY_BOARD_WASTE_MANAGEMENT\waste-awareness-site"
python -m http.server 8080
```

Then open: **http://localhost:8080**

Stop the server with `Ctrl+C`.

### Option B — Node.js (npx serve)

From the project folder:

```bash
cd "D:\Documents\PROPOSAL\PROPOSAL TO COMMERCE RECHARGABLE BULB IN NIGERIA\PROPOSAL_TO_COMMUNITY_BOARD_WASTE_MANAGEMENT\waste-awareness-site"
npx serve .
```

Follow the URL shown in the terminal (often **http://localhost:3000**).

### Option C — VS Code Live Server (optional)

If you use Visual Studio Code:
1. Install the **Live Server** extension.
2. Open the `waste-awareness-site` folder.
3. Right-click `index.html` → **Open with Live Server**.

## Editing

- Edit content in `index.html`.
- Edit styles in `styles.css`.
- Images in the “Environmental Impact (Photos)” marquee are referenced by URL in `index.html` (you can replace `src` values with your own hosted/local image paths if you add an `img/` folder).

## Deploy (GitHub Pages)

This repo is intended to be hosted via GitHub Pages:
- Repository: https://github.com/Obakam/Community-Awareness
- Branch: `main`
- Folder: `/ (root)`

After pushing changes to `main`, GitHub Pages will redeploy automatically (may take a minute).

## Notes

- The “Submit a Complaint” form opens the user’s email client via `mailto:` with prefilled content (recipient/CCs are suggestions and should be verified).
- Social “live” sections link to platform searches; they are not embedded third-party live feeds due to platform restrictions.
