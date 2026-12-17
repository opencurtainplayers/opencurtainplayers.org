# Copilot instructions for opencurtainplayers.org

Static Astro (`output: "static"`) multipage site for Open Curtain Players Inc., a
Florida nonprofit inclusive theater. It is deployed to GitHub Pages at
`https://opencurtainplayers.org`. Node is only for development, tests, and builds.
See `README.md` for full background.

## Structure

- `src/pages/*.astro`: one file per page (Home, Mission, History, Programs, Tickets,
  Contact, Accessibility, custom 404). URLs use trailing slashes (`/mission/`) to
  match `trailingSlash: "always"` in `astro.config.mjs`.
- `src/data/site.ts`: shared organization details, `navigation`, and program content.
  Reuse it instead of duplicating names, addresses, or contact details in pages.
- `src/layouts/SiteLayout.astro`: shared shell (skip link, header nav,
  `#main-content` main landmark, footer). Every page uses it with `title` and
  `description`.
- `src/components/`: `PageIntro.astro` and `LudusTickets.astro` (ticket iframe).
- `src/lib/tickets.mjs`: ticket embed URL and resize-message validation.
- `src/styles/site.css`: global styles. `public/`: static assets, `CNAME`, `robots.txt`.
- `tests/unit/` (Node test runner), `tests/e2e/` (Playwright + axe),
  `tests/live/` (live ticket-provider check, not part of CI).
- `index.md`, `_config.yml`, `_layouts/` are retained legacy Jekyll files. Astro does
  not build them; do not edit them or add new Jekyll content.

## Static, no-JavaScript expectations

- Content and navigation must render as HTML and work with JavaScript disabled. Use
  plain links and forms; do not add client-side frameworks, client routing, or
  scripts that content depends on.
- The only client script is the ticket iframe resize handler in
  `LudusTickets.astro`. Keep its origin and source checks, and keep the
  "contact our team for assistance" fallback link.
- Keep booking embedded on `/tickets/`. Do not link visitors directly to, or promote,
  the ticket provider, and do not use `document.write`.
- New pages added to `navigation` are automatically covered by the e2e and axe
  suites; pages linked elsewhere (like `/accessibility/`) must be added to the
  `pages` list in `tests/e2e/site.spec.ts`.

## Accessibility

Target WCAG 2.1 A/AA. Preserve the skip link, landmarks, `aria-current` in nav,
one logical heading hierarchy per page, descriptive link text, alt text (empty
`alt` for decorative images), visible focus, 320px reflow, and
`prefers-reduced-motion` support. Automated axe results are not certification; do
not claim WCAG conformance.

## Content accuracy

Do not invent productions, history, partners, attendance, schedules, venues, or
tax-deductibility claims. Keep the organization-provided/reported wording and the
verification notice for EIN, charity registration, and 501(c)(3) status. The listed
address is an office, not a performance venue.

## Validation

Use Node 24 (`>=22.23.4`) and `npm ci`. CI (`.github/workflows/pages.yml`) runs, and
changes should pass:

```sh
npm run format:check   # Prettier (npm run format to fix)
npm run check          # astro check (types)
npm test               # Node unit tests
npm run build          # outputs dist/
npx playwright install chromium   # first time only
npm run test:e2e       # needs a prior build; serves preview on 127.0.0.1:4322
```

`npm run test:tickets:live` hits the real provider and fails from localhost because
of its `frame-ancestors` CSP; run it only with
`LIVE_SITE_URL=https://opencurtainplayers.org`. Never weaken provider security
headers or browser security to make tests pass, and never submit purchases.
