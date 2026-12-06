# Electric Feel — Forgejo 17 Theme

An electric, minimalist dark HUD theme engineered specifically for **Forgejo 17** (`17.0.x`).

> **Design Inspiration:** Styled after the **Kerbal Space Program 2 (KSP2) VAB / Flight HUD** and an electric, minimalist dark wireframe UI — pairing an **anti-ghosting deep space-navy palette** (`#060911`–`#141824`) with crisp `1px` structural double-frames, **pixel-dotted language & diff bars**, cobalt dot-matrix headers, full-width `--------/` titlebar leaders, and self-hosted `Departure Mono` & `JetBrains Mono` typography.

---

## Screenshots

### Explore Repositories
![Forgejo Explore](screenshots/explore.png)

### Repository View (Pixel-Dotted Language Bar & Dolphin File Tree)
![Forgejo Repository](screenshots/repository.png)

### Commit Diff (Pixel-Dotted Diff Stats & Dot-Matrix Hunk Headers)
![Forgejo Commit Diff](screenshots/commit_diff.png)

---

## Features

- **100% Forgejo 17 Coverage:** Defines all 262 dark theme CSS custom properties (including OKLCH callout tokens, `--steel-*` ramp, `<stats-bar>`, `<overflow-menu>`, `.switch`, `<details class="dropdown">`, native `<dialog>`, and `.tippy-box`).
- **Anti-Ghosting Dark Palette:** Zero bright white surfaces — deep space-navy canvases (`#0c1019` / `#080c15`) with crisp `#5266a8` outer and `#2c3757` inner double-frames.
- **Pixel-Dotted Code Bars:** `#language-stats` (`stats-bar .slice`), `.diff-stats-bar`, and `.activity-bar-graph` feature a `3px × 3px` pixel-matrix overlay with stepped 2px pixel corners (preserving each language's native color).
- **KSP2 Titlebar Leaders:** Full-width `--------/` dashed leaders on `README.md`, code file viewers, and commit diff headers.
- **Self-Hosted Fonts:** Bundled `Departure Mono` (HUD/UI, full Polish & Latin diacritics) and `JetBrains Mono` (code & diffs) — zero external CDN calls.
- **KSP2 Syntax Highlighting:** Harmonized `.chroma` code highlighting and CI console ANSI colors.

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
