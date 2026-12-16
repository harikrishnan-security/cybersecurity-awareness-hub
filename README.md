# Cybersecurity Hub: private development starter

## What is included
- `index.html`: the current prototype with sample awareness cards and a local JSON import preview.
- `content-manager.html`: local form for preparing awareness/news records and exporting `content.json`.
- `content.json`: initially empty.

## Try locally
1. Open `content-manager.html` in Edge. Add a title, category, summary, and optional HTTPS source URL.
2. Click **Export content.json**.
3. Open `index.html` and choose the exported file under **Additional published content** to preview the cards.
4. Review and approve content before adding `content.json` to your private GitHub repository.

## Current limitations
This is a static demo, not a production CMS. The file picker imports content only in the local browser session. It does not auto-publish `content.json` from the repository, upload PDFs, authenticate editors, fetch news, or connect to GitHub. Production content publishing and automatic news ingestion require a build/deployment workflow and backend or approved automation.

## GitHub
Create a **private** repository named `cybersecurity-awareness-hub`, and upload these files. Do not enable GitHub Pages for employee-only content. A private repository does **not** make a normal Pages site employee-only.

## Production target
Use an approved Azure Static Web App or SharePoint with Entra tenant-restricted authentication, deny anonymous access, apply least-privilege editor roles, and use review-before-publish. The default preconfigured Entra provider is not by itself tenant restricted. Coordinate with Stahl administrators before deployment.

## Assets
The generated cybersecurity stickers are embedded in `index.html`. Visual in this file was generated with Microsoft Copilot.
