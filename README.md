# Electric Feel — Forgejo 17 Theme

An electric, minimalist dark HUD theme engineered specifically for **Forgejo 17** (`17.0.x`).

> **Design Inspiration:** Styled after the **Kerbal Space Program 2 (KSP2) VAB / Flight HUD** and an electric, minimalist dark wireframe UI — pairing an **anti-ghosting deep space-navy palette** (`#060911`–`#141824`) with crisp `1px` structural double-frames, **pixel-dotted language & diff bars**, cobalt dot-matrix headers, full-width `--------/` titlebar leaders, and self-hosted `Departure Mono` & `JetBrains Mono` typography.

---

## Screenshots

### Repository View (Corner-Ticked Telemetry Bar, Pixel-Dotted Language Bar & README Checker Strip)
![Forgejo Repository](screenshots/repository.png)

### Destructive Dialogs & Danger Zone (KSP2 Abort HUD & Diagonal Caution Hazard Bands)
![Forgejo Abort Dialog](screenshots/dialog_abort.png)

### Pull Request View (Green LAUNCH Merge Box, Dot-Matrix Comments & Pixel Resize Grip)
![Forgejo PR Merge HUD](screenshots/pr_merge_hud.png)

### Dashboard Activity Telemetry (KSP2 SAS-Green Heatmap & Activity Feed)
![Forgejo Dashboard Telemetry](screenshots/dashboard_telemetry.png)

### Commit Diff (Pixel-Dotted Diff Stats, Dot-Matrix Hunk Headers & Sticky Header)
![Forgejo Commit Diff](screenshots/commit_diff.png)

### Explore Repositories (Dolphin Double-Frame Cards & Right-Edge Status Capsules)
![Forgejo Explore](screenshots/explore.png)

---

## Features

- **100% Forgejo 17 Coverage & WCAG AA Verified:** Defines all 263+ dark theme CSS custom properties (including OKLCH callout tokens, `--steel-*` ramp, `--color-project-column-bg`, Forgejo 17 native `.button` system, `<stats-bar>`, `<progress>`, `<overflow-menu>`, `.switch`, `<details class="dropdown">`, native `<dialog>`, and `.tippy-box`) — audited across 21 live views with zero WCAG AA contrast failures.
- **Anti-Ghosting Dark Palette:** Zero bright white surfaces — deep space-navy canvases (`#0c1019` / `#080c15`) with crisp `#5266a8` outer and `#2c3757` inner double-frames plus bright `#78b4ff` corner ticks on key HUD panels.
- **KSP2 Flight HUD Windows & Modals:** Native `<dialog>` and `.ui.modal` windows feature cobalt/crimson pixel badges, uppercase `--------/` dashed leaders, `= = = =` double-dashed dividers, diagonal hazard stripe bands on warnings/errors & *Danger Zone*, and 2-row pixel checkerboard bottom strips (also on `README.md`, Wiki, Releases, Profile cards, and Auth terminal).
- **Pixel-Dotted Code & Progress Bars:** `#language-stats` (`stats-bar .slice`), storage quota bars, `.diff-stats-bar`, `.activity-bar-graph`, and native `<progress>` bars (Milestones, checklists, PR viewed files) feature stepped pixel corners and a crisp pixel-matrix overlay.
- **Tactile Controls & Telemetry:** Custom neon-green pixel-framed checkboxes, glowing radio indicators, sharp toggle switches, custom KSP2 diagonal pixel resize grip on `<textarea>`, SAS-green *LAUNCH* PR merge buttons, `// ACTIVITY TELEMETRY` SAS-green heatmap, Kanban project board columns, and dotted-rail cobalt scrollbars.
- **Self-Hosted Fonts & Syntax Highlighting:** Bundled `Departure Mono` (HUD/UI, full Polish & Latin diacritics) and `JetBrains Mono` (code & diffs) — zero external CDN calls — paired with harmonized `.chroma`, `.CodeMirror`, and CI Actions ANSI colors.

---

## Installation

### Option A: Docker (Recommended)

1. **Copy the theme CSS and bundled fonts** into your Forgejo data directory (mounted as `/data` inside the container):
   ```bash
   FORGEJO_DATA="/path/to/forgejo-data"
   mkdir -p "${FORGEJO_DATA}/gitea/public/assets/css" "${FORGEJO_DATA}/gitea/public/assets/fonts"
   cp assets/css/theme-ksp2-hud.css "${FORGEJO_DATA}/gitea/public/assets/css/"
   cp assets/fonts/* "${FORGEJO_DATA}/gitea/public/assets/fonts/"
   ```

2. **Register the theme** in your `docker-compose.yml` under `environment`:
   ```yaml
   environment:
     # Add ksp2-hud to the available themes list:
     - FORGEJO__ui__THEMES=forgejo-auto,forgejo-light,forgejo-dark,ksp2-hud
     # Optional: make it the default theme for all visitors
     - FORGEJO__ui__DEFAULT_THEME=ksp2-hud
   ```

3. **Recreate the container** so Forgejo picks up the updated environment variables:
   ```bash
   docker compose up -d
   ```

4. **Select the theme** (if not set as default): go to **Settings → Appearance → Theme** and choose **`ksp2-hud`**, then hard-refresh (`Ctrl+Shift+R`).

---

### Option B: Bare-Metal / Systemd Installation

1. Copy the assets into your Forgejo custom public directory (typically `/var/lib/forgejo/custom/public/assets/`):
   ```bash
   sudo mkdir -p /var/lib/forgejo/custom/public/assets/css /var/lib/forgejo/custom/public/assets/fonts
   sudo cp assets/css/theme-ksp2-hud.css /var/lib/forgejo/custom/public/assets/css/
   sudo cp assets/fonts/* /var/lib/forgejo/custom/public/assets/fonts/
   sudo chown -R git:git /var/lib/forgejo/custom/public/assets
   ```

2. Edit your `app.ini` under `[ui]`:
   ```ini
   [ui]
   THEMES = forgejo-auto,forgejo-light,forgejo-dark,ksp2-hud
   DEFAULT_THEME = ksp2-hud
   ```

3. Restart Forgejo:
   ```bash
   sudo systemctl restart forgejo
   ```

---

## Color Palette Summary

| Role | Token | Hex |
| :--- | :--- | :--- |
| Main Canvas / File Tree | `--ksp-view` | `#0c1019` |
| Code Viewer Canvas | `--ksp-code` | `#080c15` |
| Card / Window Chassis | `--ksp-window` | `#141824` |
| Outer Structural Frame | `--ksp-border-outer` | `#5266a8` |
| Inner Recessed Divider | `--ksp-border-inner` | `#2c3757` |
| Primary Cobalt Accent | `--ksp-cobalt` | `#5a72f2` |
| SAS Green (Active / Added) | `--ksp-green` | `#2ce86e` |
| Orbit Yellow (Warnings) | `--ksp-yellow` | `#c8d65a` |
| Horizon Amber (Metrics) | `--ksp-amber` | `#e09a4b` |
| Sea-Level Magenta (Keywords) | `--ksp-magenta` | `#d95cc6` |
| Abort Crimson (Errors / Removed) | `--ksp-red` | `#f05252` |

---

## License

MIT License — see [LICENSE](LICENSE). Bundled fonts (`Departure Mono`, `JetBrains Mono`) remain under their respective open-source font licenses (SIL OFL 1.1).
