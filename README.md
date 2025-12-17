# putnam-lease-this-exotic-demo

Static, mobile-first demo for the **"LEASE THIS EXOTIC"** flow (Putnam Leasing pilot).

This repo is intentionally **dead simple**: plain HTML + CSS, no frameworks, no build step, no JS.
It’s designed to be opened on a phone during a Zoom and walked through in under 60 seconds.

## Pages

- `index.html` — Start screen (center CTA button)
- `step-1-vehicle.html` — Step 1: Vehicle details
- `step-2-info.html` — Step 2: Customer info
- `success.html` — Success confirmation

## Mobile UX goals

- **Big tap targets** (thumb-friendly)
- **Sticky action bar** (Next / Previous / Submit always reachable)
- **Progress indicator** (where you are + what’s next)
- **Clear end state** (success screen)

## Run locally

Just open `index.html` in a browser.

If you want a local server (recommended for testing on mobile):

```bash
python3 -m http.server 8080
```

Then open: `http://localhost:8080`

## Deploy on GitHub Pages (fast)

1. Create a new GitHub repo named: `putnam-lease-this-exotic-demo`
2. Upload these files (or push via git)
3. In GitHub:
   - **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` / `(root)`
4. GitHub will give you a public URL you can text/share in Zoom.

## Notes

- Forms are **static**. They validate required fields but **do not send/store data**.
- Inputs omit `name=""` attributes so the URL stays clean on GitHub Pages.
- Colors are grayscale by design for an early-stage demo. You can later align to Putnam’s brand palette.
