# ac-remote-web-ui

# Read.md — Smart Remote Web App (UI styling workspace)

This repo is a **styling-only workspace** for a smart-home remote web app. It
contains just the presentation layer: `index.html` (screen shells + dialogs)
and `style.css` (the complete design system). The application logic, 3D scene
code, and cloud backend live elsewhere, are owned by the project owner, and are
not part of this repo — do not ask for them, reconstruct them, or write new JS
that assumes their internals.

## What you can do here

- Restyle ANYTHING visual in `style.css`: colors, typography, spacing, radii,
  shadows, glassmorphism, gradients, animations, light/dark themes, responsive
  behavior. This file styles every screen and component in the app.
- Edit static markup in `index.html`: screen shells, dialog layouts, labels,
  icons (inline SVG), section ordering, decorative wrappers.

## Hard rules (breaking these breaks the live product)

1. **Never rename or remove `id` attributes or `data-*` attributes** in
   `index.html`. The app's JS (not in this repo) wires every control by id.
   You may add new elements/classes freely; existing ids are load-bearing.
2. **Never rename existing CSS class selectors** in `style.css` — most classes
   are referenced from JS-generated markup you can't see. Restyle the rules'
   DECLARATIONS as much as you like; add new classes freely; don't delete or
   rename selectors.
3. **All colors go through the CSS custom properties** defined at the top of
   `style.css` (light theme in `:root`, dark under `[data-theme="dark"]`).
   Change the token values to retheme; never hardcode hex in component rules.
   Both themes must stay readable — check contrast in each.
4. The `<script type="importmap">` and `<script type="module">` tags in
   `index.html` must stay exactly as they are.
5. **No frameworks, no build tools, no npm.** This deploys as-is to a static
   host. Plain CSS + HTML only.
6. `config.js` here is a placeholder — leave it alone.

## Previewing your work

Locally, the app can only render its login screen (there's no backend access
from this workspace — intentional). The effective workflow for everything else:

1. Open the LIVE app (ask the owner for the URL) in Chrome.
2. DevTools → Sources → Overrides (or a local-override extension): point the
   live site's `style.css` at your edited copy.
3. Iterate against the real, running app; commit the final CSS here.

Pure-CSS changes preview perfectly this way. For `index.html` structure
changes, describe the intent clearly in the PR — the owner tests those against
the real system before deploying.

## Handing changes back

Branch + PR in this repo. The owner reviews and deploys manually — nothing
here auto-deploys. One visual theme/area per PR keeps review easy.

The debug website is https://iqballlshahh.github.io/ac-remote-web/
