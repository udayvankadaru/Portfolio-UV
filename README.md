# Uday Sai Vankadaru — Developer Portfolio

A responsive, internship-focused personal website for a third-year B.Tech Computer Science & Engineering student at Amrita Sai Institute of Science & Technology.

## Website

The rebuilt portfolio is in [docs/index.html](docs/index.html). It uses standalone HTML and CSS, with no build step or third-party JavaScript dependencies.

- Responsive dark interface, keyboard-accessible navigation and reduced-motion support.
- Featured projects: AgriScanAI, Job Tracker CLI and Hand Gesture VFX.
- Skills, education, hackathon achievements and course credentials.
- LinkedIn and GitHub links.
- Print-friendly one-page résumé layout: select **Print / save resume PDF** and choose Save as PDF in your browser.

## Run locally

```bash
git clone https://github.com/udayvankadaru/Portfolio-UV.git
cd Portfolio-UV
python -m http.server 8000 --directory docs
```

Open http://localhost:8000 in your browser.

## Publish with GitHub Pages

1. Open [repository Pages settings](https://github.com/udayvankadaru/Portfolio-UV/settings/pages).
2. Under Build and deployment, select **Deploy from a branch**.
3. Choose **main** and **/docs**, then save.
4. After GitHub confirms deployment, open https://udayvankadaru.github.io/Portfolio-UV/.

The URL is the expected GitHub Pages address; deployment has not yet been confirmed.

## Repository structure

- `docs/index.html` — complete standalone portfolio and print résumé.
- Root Vite and TypeScript configuration — retained from the earlier incomplete React scaffold; not required by the standalone website.

The original React source was unavailable. This is a replacement static implementation, not a recovery of that missing source.

## Contact

[GitHub](https://github.com/udayvankadaru) · [LinkedIn](https://www.linkedin.com/in/uday-vankadaru-71a1a3175)

## Status

Source committed; live hosting and browser rendering have not yet been independently verified.
