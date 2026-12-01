---
title: "Top Bar and Menus"
---

# Top Bar and Menus

> **Sources**
> `dotfiles/waybar/config.jsonc`, `style.css`, `scripts/`, `calendar/calendar.js`, `arrange/arrange.js` as of 2026-12-01. Back to [NixOS Setup Index](index.html).

> **Summary**
> The bar is **Waybar**. Simple items (clock, battery) are Waybar's own modules; everything that opens a menu is a **small shell script** that shows a **wofi** list just under the bar. The calendar and Arrange bar are small **GTK 4 windows I wrote in JavaScript**, run with `hypr-gjs`.

## Files in `~/.config/waybar/` (→ `dotfiles/waybar/`)

| File | What it is |
| --- | --- |
| `config.jsonc` | Which modules show, where, and what clicking does |
| `style.css` | Look; imports `colors.css` |
| `colors.css` | Theme colors (**generated** by the theme system) |
| `scripts/` | One script per menu, plus `lib.sh` (shared menu code) and `dropdown.css` (menu look, generated) |
| `calendar/calendar.js` | Calendar window |
| `arrange/arrange.js` | Arrange bar window |

**Reload the bar:** `pkill -SIGUSR2 waybar`. **Restart it:** `pkill waybar; waybar &`. **Hide/show:** Super+Shift+Space.

## Layout

| Left | Center | Right |
| --- | --- | --- |
| NixOS launcher button | Clock (click → calendar) | Recording timer (only while recording) |
| Workspaces 1–5 (always shown) | Weather (wttr.in) | `‹` drawer: tray, CPU, memory, brightness |
| ✻ Claude usage drawer (hidden until hover) | Media controls (only while something plays) | Bluetooth, Wi-Fi, volume |
| | | Power-mode icon, battery |
| | | DND bell, settings gear |

- **Weather:** location comes from the internet connection. To pin a city, set `LOCATION` in `scripts/weather.sh`. Click for the forecast.
- **Media controls:** click play/pause, right-click next, middle-click previous (uses `playerctl`/MPRIS).
- **Volume:** scroll to change, right-click mute, middle-click opens pavucontrol.

## Pop-down menus

All open under the top-right of the bar (`DROP_X=-35` so they don't run off screen). **Click the icon again or press Esc to close.** Each ends with a "…settings" entry for the full app.

| Menu | Script | Contents | Talks to |
| --- | --- | --- | --- |
| Power | `power.sh` | Low power / Balanced / Performance, ● on current. Icon: leaf / speedometer / fast speedometer | `powerprofilesctl` |
| Wi-Fi | `wifi.sh` | On/off, networks with signal and 🔒, click to connect (asks password). Enterprise networks like TUwifi open full settings | `nmcli` |
| Bluetooth | `bluetooth.sh` | On/off, paired devices, "Scan for new devices…" (8 s) | `bluetoothctl` |
| Volume | `volume.sh` | Mute, 25/50/75/100%, output/input device, mic mute | `wpctl` (no `pactl` installed) |
| Brightness | `brightness.sh` (in the drawer) | 100–5%, ±10%, **Text size…** (display scale) | `brightnessctl`, `display.lua` |
| Do Not Disturb | `dnd.sh` | 1 h, 3 h, until 8 AM, until turned off. Right-click toggles | `makoctl mode` + a systemd timer |
| Settings | `settings-menu.sh` | Wi-Fi, Bluetooth, Audio, System monitor, Display, Theme, Wallpaper, Clipboard history, Arrange bar, Lock, Power | — |

**How a menu script works:** `lib.sh` provides `dropdown "Title"`, which pipes a list into `wofi --dmenu` at the top-right. `close_if_open` runs first so a second click closes the menu instead of opening another.

## Claude usage drawer (✻)

- **Hover** the ✻ to slide out two bars: `session ━━━━ 35%` and `week ━━━━ 6%`.
- These are the **real plan limits** (same as Claude Code's `/usage`): session = 5-hour window, week = 7-day limit. Orange normally, yellow ≥ 70%, red ≥ 90%. Drops to 0% after a reset.
- **Click** for a menu with reset times and token counts (this session, today, last 7 days).

```mermaid
flowchart LR
    A[Claude Code] -->|status line JSON| B[claude-statusline.js]
    B -->|saves| C[~/.cache/claude-usage/limits.json]
    D[~/.claude/projects/*.jsonl logs] --> E[claude-usage.js]
    C --> E
    E -->|every 30 s| F[Waybar ✻ drawer]
```

- Claude Code only shares the limits with a **status line**, so `~/.claude/settings.json` has `statusLine` = `node ~/.config/waybar/scripts/claude-statusline.js`. The bars only update **while Claude Code is open**.
- To remove: delete `statusLine` from `~/.claude/settings.json`.

## Calendar (clock click or Super+Ctrl+C)

My own GTK 4 window (`calendar/calendar.js`), not an installed app. It reads the **Obsidian vault straight from disk** (no API key):

- Finds the vault from `~/.config/obsidian/obsidian.json`.
- **Highlights days** that have a daily note (`YYYY-MM-DD.md` anywhere in the vault), tasks, or notes edited that day.
- **Tasks** count for a day if they're checkboxes in that day's daily note, or have `📅 2026-12-01`, `due:: 2026-12-01`, `⏳`/`scheduled::` dates.
- Click a day → list of its note, tasks and edited notes; click one to open it in Obsidian (`obsidian://open?vault=cybersecurity&file=…`). "Create daily note" if there isn't one.
- Shows a 3-day forecast from wttr.in.
- Closes on Esc (with the pointer over it), a second clock click, Super+Ctrl+C, or opening a note. It does **not** close when focus moves away (changed 2026-12-01: with focus-follows-mouse it closed as soon as the pointer left the clock).

**How it launches:** `scripts/calendar.sh` → `scripts/gjs-run.sh` → `hypr-gjs` (from `configuration.nix`). GNOME Calendar is also installed but isn't linked to the vault.

## Arrange bar (Settings → Arrange bar, or `arrange-bar`)

Waybar can't drag-and-drop, so this is a separate window with four lists: **Left, Center, Right, Not shown**. Drag items between them; the bar updates when you drop. "Reset to default" restores the original layout. It rewrites the `modules-left/center/right` lines in `config.jsonc`.

## Choices

| Choice | Why |
| --- | --- |
| wofi menus instead of tray apps | Matches Omarchy; one consistent look, themed with the rest |
| Scripts read `wpctl`/`nmcli` directly | No extra daemons; `pactl` isn't installed |
| GTK windows in gjs for calendar/arrange | Waybar can't show a rich calendar or do drag-and-drop |
| Claude limits via status line | Only official place Claude Code exposes plan limits |

> **Common mistakes**
> - **Process names have a `-wrapped` suffix on NixOS** (`.waybar-wrapped`, `.wofi-wrapped`). `pkill -x waybar` matches nothing. Use `pkill waybar` and `pkill -f "^wofi --dmenu"`.
> - **Icons are Nerd Font characters.** If one shows as an empty box, the font isn't installed or Waybar started before it was; restart Waybar. More in [Menus and icons](troubleshooting.html#menus-and-icons).


<script type="module">
  // GitHub Pages doesn't draw Mermaid diagrams by itself; this turns the code blocks into diagrams.
  import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.esm.min.mjs";
  // Jekyll wraps the block as div.language-mermaid; plain kramdown makes <pre><code class="language-mermaid">
  document.querySelectorAll("div.language-mermaid, code.language-mermaid").forEach(el => {
    const block = el.matches("code") ? (el.closest("div.language-mermaid") || el.closest("pre") || el) : el;
    if (!block.isConnected) return;
    const div = document.createElement("div");
    div.className = "mermaid";
    div.textContent = el.textContent;
    block.replaceWith(div);
  });
  mermaid.initialize({ startOnLoad: false, theme: "neutral" });
  mermaid.run();
</script>
