# AICOVEX TECHNOLOGIES — Website

Premium, single-page marketing site for **AICOVEX TECHNOLOGIES**, covering five
disciplines: **AI, Software, Web & Product, Automation (software), and Industrial
Automation** (PLC · VFD · HMI · Drives · SCADA · Control Panels).

Design direction: a control-room HMI aesthetic — graphite ground, signal-cyan +
copper-amber dual accents, monospace instrument labels, live hero canvas
(flowing signal lines + rotating drive ring), scroll-reveal panels, animated
counters, light/dark themes, fully responsive, reduced-motion aware.

Everything is in one self-contained `index.html` — no build step, no external
requests, no dependencies.

## Preview locally

Just open the file:

```bash
open index.html          # macOS
# or serve it
npx serve .              # then visit the printed URL
python3 -m http.server   # then visit http://localhost:8000
```

## Deploy to Vercel

This site lives in the `aicovex-website/` subfolder of the repo. Two options:

**A. From the Vercel dashboard (easiest)**
1. Import the `vs-tech` repo.
2. Set **Root Directory** to `aicovex-website`.
3. Framework preset: **Other** (no build command, output = the folder). Deploy.

**B. From the CLI**
```bash
cd aicovex-website
npx vercel --prod
```

## Before going live — fill these in

The copy is real and final except for contact details, which are placeholders:

- **Email** — `hello@aicovex.tech` → your real address
- **Phone** — `+91 00000 00000` → your real number
- **Studio / address** — "Add your city / address"
- **Social links** — the footer LinkedIn / X / GitHub icons point to `#`
- **Contact form** — currently front-end only (shows a thank-you message). To
  receive submissions, wire the `<form id="contactForm">` to Formspree, Getform,
  a Vercel serverless function, or your CRM.

Search `index.html` for those strings to update them.
