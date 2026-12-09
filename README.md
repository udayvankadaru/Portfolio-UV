# Uday Sai Portfolio

A responsive personal portfolio for **Vankadaru Uday Sai Satyananda**, a B.Tech Computer Science & Engineering student at Amrita Sai Institute of Science & Technology, Vijayawada.

The site is a single-page React + Vite portfolio with a dark developer-editorial visual system, accessible navigation, responsive layouts, restrained motion, and verified-only project and credential content.

> **Repository status:** Source upload incomplete. The current default branch contains configuration files and `index.html`, but not the `src/` or `public/` folders described below. Restore those files before running or deploying the app. The following describes the intended portfolio.

## Included

- Responsive portfolio layout for desktop, tablet, and mobile
- Accessible desktop navigation and mobile menu
- Featured AgriScanAI project area with GitHub link
- Skills, experience, education, certifications, and contact sections
- Resume placeholder modal for adding a PDF later
- Reduced-motion support
- SVG favicon and robots.txt
- Standalone Vite, TypeScript, and Tailwind configuration

## Requirements

- Node.js 20 or newer
- npm 10 or newer, or pnpm 9 or newer

## Run locally (after restoring source files)

```bash
git clone https://github.com/udayvankadaru/Portfolio-UV.git
cd Portfolio-UV
npm install
npm run dev
```

Then open the local URL printed by Vite.

## Validate and build

```bash
npm run typecheck
npm run build
npm run preview
```

## Customize

Most content lives in `src/App.tsx`. Global tokens, layout, responsive rules, and motion live in `src/index.css`.

To add a resume:

1. Put the PDF in `public/`.
2. Update the resume placeholder button in `src/App.tsx` to point to the file.

Before publishing, replace the page metadata in `index.html` with the final production title, description, and social preview image if one is added.

## Project structure

```text
.
├── public/
│   ├── favicon.svg
│   └── robots.txt
├── src/
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   ├── components/
│   ├── hooks/
│   └── lib/
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## License

Add the license that matches how you want this portfolio code and content to be reused.