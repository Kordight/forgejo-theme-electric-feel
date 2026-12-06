# Electric Feel — Forgejo 17 Theme

An electric, minimalist dark wireframe HUD theme engineered specifically for **Forgejo 17** (`17.0.x`).

> **Design Inspiration:** Styled after the **Kerbal Space Program 2 (KSP2)** UI and a retro-electric, Cold-War-meets-NASApunk telemetry aesthetic — pairing an **anti-ghosting deep space-navy palette** (`#060911`–`#141824`) with crisp `1px` double-frames, **pixel-dotted language & progress bars**, cobalt dot-matrix headers, full-width `--------/` titlebar leaders, diagonal caution hazard bands, 2-row pixel checkerboard bottom strips, and self-hosted `Departure Mono` & `JetBrains Mono` typography.

---

## Screenshots

### Repository View (Corner-Ticked Summary, Pixel-Dotted Language Bar & README Checker Strip)
![Forgejo Repository](screenshots/repository.png)

### Destructive Dialogs & Danger Zone (Alert HUD Frame & Diagonal Caution Hazard Bands)
![Forgejo Destructive Dialog](screenshots/dialog_abort.png)

### Pull Request View (Bracketed Merge CTA, Telemetry Status Rail & Pixel Resize Grip)
![Forgejo Pull Request](screenshots/pr_merge_hud.png)

### Dashboard Activity Telemetry (Custom Telemetry Heatmap & Activity Feed)
![Forgejo Dashboard Telemetry](screenshots/dashboard_telemetry.png)

### Kanban Project Board (Dot-Matrix Columns, Amber Counters & Status Capsules)
![Forgejo Kanban Projects](screenshots/kanban_projects.png)

### Commit Diff (Pixel-Dotted Diff Stats, Dot-Matrix Hunk Headers & Sticky Header)
![Forgejo Commit Diff](screenshots/commit_diff.png)

### Explore Repositories (Double-Frame Cards & Vertical Status Capsules)
![Forgejo Explore](screenshots/explore.png)

---

## Features

- **100% Forgejo 17 Coverage & WCAG 2.1 AA Verified:** Defines all dark theme CSS custom properties (including OKLCH callout tokens, `--steel-*` ramp, `--color-project-column-bg`, Forgejo 17 native `.button` system, `<stats-bar>`, `<progress>`, `<overflow-menu>`, `.switch`, `<details class="dropdown">`, native `<dialog>`, and `.tippy-box`) — audited across 21 live views with zero WCAG AA contrast failures.
- **Anti-Ghosting Dark Palette:** Zero bright white surfaces — deep space-navy canvases (`#0c1019` / `#080c15`) with crisp `#5266a8` outer and `#2c3757` inner double-frames plus bright `#78b4ff` corner ticks on key HUD panels.
- **Framed Modals, Alerts & Hazard Zones:** Native `<dialog>` and `.ui.modal` windows feature pixel indicator badges, uppercase `--------/` dashed titlebar leaders, `= = = =` double-dashed dividers, diagonal hazard stripe bands on warnings/errors & *Danger Zone*, `[ ... ]` bracketed hero CTAs, and 2-row pixel checkerboard bottom strips (also on `README.md`, Wiki, Releases, Profile cards, Kanban columns, and Auth terminal).
- **Pixel-Dotted Language & Progress Bars:** `#language-stats` (`stats-bar .slice`), storage quota bars, `.diff-stats-bar`, `.activity-bar-graph`, and native `<progress>` bars (Milestones, checklists, PR viewed files) feature stepped pixel corners and a crisp pixel-matrix overlay.
- **Tactile Controls & Cross-Browser Polish:** Custom neon-green pixel-framed checkboxes, glowing radio indicators, sharp toggle switches, telemetry range sliders (`input[type="range"]`), custom diagonal pixel resize grip (`⤡`) on `<textarea>` (Chromium + Firefox), dashed keyboard `:focus-visible` frames, `// ACTIVITY TELEMETRY` heatmap ramp, recessed file path breadcrumb pills, and thin cobalt scrollbars (Chromium + Firefox).
- **Self-Hosted Fonts & Syntax Highlighting:** Bundled `Departure Mono` (HUD/UI, full Polish & Latin diacritics) and `JetBrains Mono` (code & diffs) — zero external CDN calls — paired with harmonized `.chroma`, `.CodeMirror`, and CI Actions ANSI colors.

---

## Installation

### Option A: Docker (Recommended)

1. **Copy the theme CSS and bundled fonts** into your Forgejo data directory (mounted as `/data` inside the container):
   ```bash
   FORGEJO_DATA="/path/to/forgejo-data"
   mkdir -p "${FORGEJO_DATA}/gitea/public/assets/css" "${FORGEJO_DATA}/gitea/public/assets/fonts"
   cp assets/css/theme-electric-feel.css "${FORGEJO_DATA}/gitea/public/assets/css/"
   cp assets/fonts/* "${FORGEJO_DATA}/gitea/public/assets/fonts/"
   ```

2. **Register the theme** in your `docker-compose.yml` under `environment`:
   ```yaml
   environment:
     # Add electric-feel to the available themes list:
     - FORGEJO__ui__THEMES=forgejo-auto,forgejo-light,forgejo-dark,electric-feel
     # Optional: make it the default theme for all visitors
     - FORGEJO__ui__DEFAULT_THEME=electric-feel
   ```

3. **Recreate the container** so Forgejo picks up the updated environment variables:
   ```bash
   docker compose up -d
   ```

4. **Select the theme** (if not set as default): go to **Settings → Appearance → Theme** and choose **`electric-feel`**, then hard-refresh (`Ctrl+Shift+R`).

---

### Option B: Bare-Metal / Systemd Installation

1. Copy the assets into your Forgejo custom public directory (typically `/var/lib/forgejo/custom/public/assets/`):
   ```bash
   sudo mkdir -p /var/lib/forgejo/custom/public/assets/css /var/lib/forgejo/custom/public/assets/fonts
   sudo cp assets/css/theme-electric-feel.css /var/lib/forgejo/custom/public/assets/css/
   sudo cp assets/fonts/* /var/lib/forgejo/custom/public/assets/fonts/
   sudo chown -R git:git /var/lib/forgejo/custom/public/assets
   ```

2. Edit your `app.ini` under `[ui]`:
   ```ini
   [ui]
   THEMES = forgejo-auto,forgejo-light,forgejo-dark,electric-feel
   DEFAULT_THEME = electric-feel
   ```

3. Restart Forgejo:
   ```bash
   sudo systemctl restart forgejo
   ```

---

## Color Palette Summary

| Role | Token | Hex |
| :--- | :--- | :--- |
| Deepest Recessed Well | `--ef-void` | `#060911` |
| Main Canvas / File Tree | `--ef-view` | `#0c1019` |
| Code Viewer Canvas | `--ef-code` | `#080c15` |
| Card / Window Chassis | `--ef-window` | `#141824` |
| Outer Structural Frame | `--ef-border-outer` | `#5266a8` |
| Inner Recessed Divider | `--ef-border-inner` | `#2c3757` |
| Pixel Checker Strip | `--ef-checker` | `#3d5ba8` |
| Corner Ticks & Focus | `--ef-corner-tick` | `#78b4ff` |
| Primary Cobalt Accent | `--ef-cobalt` | `#5a72f2` |
| Signal Green (Active / Added / Merge) | `--ef-green` | `#2ce86e` |
| Caution Yellow (Warnings) | `--ef-yellow` | `#c8d65a` |
| Telemetry Amber (Counters / Metrics) | `--ef-amber` | `#e09a4b` |
| Accent Magenta (Keywords / Merged) | `--ef-magenta` | `#d95cc6` |
| Alert Crimson (Errors / Destructive) | `--ef-red` | `#f05252` |
| Primary Text | `--ef-text` | `#e6eefc` |
| Muted Metadata (WCAG AA) | `--ef-text-muted` | `#7d94bc` |

---

## License

MIT License — see [LICENSE](LICENSE). Bundled fonts (`Departure Mono`, `JetBrains Mono`) remain under their respective open-source font licenses (SIL OFL 1.1).
