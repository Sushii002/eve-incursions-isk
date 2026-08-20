# Incursions ISK/h Calculator

A single-file, static web app that turns an EVE Online wallet journal into an ISK/hour report for null-sec incursion fleets. Paste your journal text or connect your character(s) directly via EVE SSO — everything runs client-side in the browser, with no backend server.

**Live app:** https://incursions-isk.vercel.app

---

## Features

### Two ways to get your data
- **Paste mode** — Select and copy your wallet journal in-game (`Ctrl+A`, `Ctrl+C`) and paste it into the textarea. The app parses `Corporate Reward Payout` / `Corporate Reward Tax` lines directly from the pasted text.
- **Connect EVE Online mode** — Log in with EVE SSO (OAuth2 + PKCE) to pull your wallet journal automatically from ESI, no copy/pasting required. Multiple characters can be connected and combined at once (e.g. main + alts in the same fleet).

### Multi-language wallet parsing
The paste-mode parser recognizes wallet entries in **English, Spanish, Russian, and French**, so it works regardless of your EVE client's language setting.

### Automatic site detection & LP calculation
- Detects each completed incursion site from payout amounts and matches it against a lookup table of known null-sec site tiers (Staging, Vanguard, Assault, Headquarters, Mothership — including documented diluted-fleet payout tiers).
- Converts LP earned into ISK using an adjustable **ISK-per-LP** rate.
- Unmatched/unusual payouts are shown as "unresolved" rather than guessed at, to avoid silently wrong numbers.

### Corp tax handling
- **Paste mode**: pairs each payout with its corresponding tax line from the journal automatically.
- **Connect mode**: ESI's character wallet doesn't expose a tax line, so the app looks up your corporation's public ISK and LP tax rates automatically. You can also override with a manual tax percentage.
- The UI clearly indicates whether the tax rate shown was auto-detected or manually entered.

### Session & time-based analysis
- Groups completed sites into "sessions" based on a configurable time gap (default 30 minutes between sites).
- Estimates active/grinding time per session, including a corrected estimate for the very first site of a session (which has no prior site to measure a duration against).
- Filter results by **All**, **Last session**, **Last 24h**, **Last 7 days**, or **Last 14 days**.

### Charts (2+ characters only)
- **Character Contribution** — bar chart of net ISK contributed per connected character.
- **Activity Timeline** — scatter chart showing when each character completed sites, making fleet-seat gaps between characters visible.

Charts only appear once two or more characters have data loaded, since a single character has nothing to compare against.

### Shareable summary
Generates a copy-pasteable text summary (ISK/h, total earned, sites completed by type, site duration stats, time period) formatted for posting in Discord/fleet chat.

---

## How to use it

1. Open `index.html` in any modern browser (or visit the hosted version).
2. Choose **Paste mode** or **Connect EVE Online**:
   - *Paste mode*: paste your wallet journal into the text box.
   - *Connect mode*: click **Log in with EVE Online** and authorize the requested scope. Repeat "+ Add another character" for additional alts.
3. Adjust settings as needed:
   - **ISK per LP** — your current LP sell price.
   - **Session cutoff (min)** — how many minutes of inactivity separates one session from the next.
   - **Corp ISK tax rate (%)** / **Corp LP tax rate (%)** — auto-filled when possible, editable otherwise.
4. Use the filter buttons to narrow the results to a specific period.
5. Copy the generated summary to share with your fleet.

---

## Technical notes

- **Single file, no build step.** Everything (HTML, CSS, JS) lives in `index.html`. The only external dependencies are loaded from CDN: Google Fonts (Rajdhani, Inter, JetBrains Mono) and [Chart.js](https://www.chartjs.org/) 4.5.0.
- **No backend.** Wallet data is parsed and processed entirely in the browser. In Connect mode, requests go straight from the browser to EVE's ESI API.
- **EVE SSO / ESI integration:**
  - Uses OAuth2 Authorization Code flow with PKCE (no client secret required).
  - Requested scope: `esi-wallet.read_character_wallet.v1`.
  - Sends an `X-Compatibility-Date` header on ESI requests, since ESI now versions its API by date rather than by endpoint version.
  - Connected character sessions (refresh tokens) are persisted in `localStorage` so you don't have to re-authenticate every visit; the PKCE `code_verifier`/`state` pair used only during the login redirect lives briefly in `sessionStorage`.
  - If you fork this app to run it under your own domain, you'll need to register your own EVE Developer application and update the `ESI_CLIENT_ID` and `ESI_REDIRECT_URI` constants in the script — the shipped client ID is tied to the app's own hosted redirect URI.
- **Null-sec only.** The site lookup table only covers null-sec/low-sec incursion site payouts; high-sec incursions aren't supported.
- **Security:** any text originating outside the app's own code (character names, error messages) is HTML-escaped before being rendered, to avoid injecting untrusted content into the page.

---

## Known limitations

- Site type detection relies on exact payout amounts matching a fixed lookup table; unusual fleet sizes/dilution not in the table will show as "unresolved" instead of being guessed.
- In Connect mode, gross payout and tax are reconstructed from the corporation's *current* public tax rate — if the corp's tax rate changed between when a site was run and when you load the app, historical figures may be slightly off.
- Charts require at least two connected characters with loaded data to display.

---

## License

MIT License
