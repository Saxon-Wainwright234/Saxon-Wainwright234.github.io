---
title: "Hyprland"
---

# Hyprland

> **Sources**
> `dotfiles/hypr/hyprland.lua` (430 lines) and `hyprctl binds -j` on 2026-12-01; every keybind below matched the live config. Back to [NixOS Setup Index](index.html).

> **Summary**
> Hyprland 0.57 uses a **Lua** config (`hyprland.lua`), not the older `hyprland.conf` syntax. Keybinds follow **Omarchy's defaults**. Every bind has a description, so **Super+K** shows a searchable cheat sheet that is always up to date.

## Files in `~/.config/hypr/` (→ `dotfiles/hypr/`)

| File | Purpose | Edited by |
| --- | --- | --- |
| `hyprland.lua` | Main config | Me |
| `hyprland.lua.bak` | Original file before the Omarchy keybinds | — |
| `display.lua` | Display scale (`return 1.25`) | Text size menu |
| `theme.lua` | Border colors | Theme system (generated) |
| `hypridle.conf` | Idle timings, see [Login, Lock and Idle](login-lock-idle.html) | Me |
| `hyprlock.conf`, `hyprlock-colors.conf` | Lock screen, its colors | Me / theme system |
| `scripts/battery-care.sh`, `scripts/osd-brightness.sh` | Battery care, brightness slider | Me |

**Apply changes:** run `hyprctl reload` (Hyprland also usually reloads on save **(added)**). Then check **`hyprctl configerrors`** (empty = fine).

### Lua syntax cheat sheet

```lua
hl.config({ general = { border_size = 1 } })            -- settings
hl.bind(keys, hl.dsp.exec_cmd("kitty"), { description = "…" })  -- a keybind
hl.window_rule({ name = "x", match = { class = "^kitty$" }, float = true })
hl.on("hyprland.start", function() hl.exec_cmd("waybar") end)   -- autostart
```

In my file, binds go through a helper: `bind(mainMod .. " + Return", hl.dsp.exec_cmd(...), "Apps: Terminal")`. The text before the colon is the **group** shown in the cheat sheet.

Running a Hyprland action from a shell: `hyprctl dispatch 'hl.dsp.exec_cmd("waybar")'`.

## Display

- Monitor `eDP-1`, 1920×1200 @ 60 Hz, `mode = "preferred"`, `position = "auto"`.
- **Scale** is read from `display.lua` (currently **1.25**). Change it from the bar: brightness menu → **Text size**: Small 1.25×, Default 1.5×, Large 1.6×, Extra large 2×. Only these divide 1920×1200 cleanly; other values blur or are refused.

## Look

| Setting | Value | Note |
| --- | --- | --- |
| `border_size` | **1** | Halved from 2 on 2026-11-30 |
| `gaps_in` / `gaps_out` | **3 / 10** | Halved from 5 / 20 on 2026-11-30 |
| `rounding` | 10 | Rounded corners |
| Layout | `dwindle` | Windows split in a spiral |
| Shadow, blur, animations | On | Hyprland's default curves |
| Border colors | From `theme.lua` | Set by the theme switcher |
| Cursor | Bibata-Modern-Classic, 24 px | `XCURSOR_THEME` env + `hyprctl setcursor` + gsettings |

## Autostart (`hl.on("hyprland.start", …)`)

Runs once at login, in this order:

1. `waybar` — top bar
2. `awww-daemon` — wallpaper daemon, then `theme/wallpaper.sh restore`
3. `theme/apply.sh` — re-apply the current theme
4. `wl-paste --watch cliphist store` (text and images) — clipboard history
5. Cursor setup (`hyprctl setcursor`, gsettings)
6. `mako` — notifications
7. `swayosd-server` — volume/brightness slider
8. `hyprshell run` — Alt+Tab switcher
9. `hypr/scripts/battery-care.sh`

hypridle is **not** here; it runs as a systemd user service.

> **Order matters**
> Waybar and `apply.sh` start at almost the same moment. `apply.sh` used to send Waybar a reload signal before Waybar could handle it, which **killed the bar** on some boots. Fixed: `apply.sh` skips Waybar if it started less than 5 s ago. See [Top bar missing](troubleshooting.html#top-bar-missing).

## Keybinds

`mainMod` = **Super**. Press **Super+K** for the live, searchable list.

### Apps

| Keys | Action |
| --- | --- |
| Super+Return | Terminal (kitty) |
| Super+Space | App launcher (wofi) |
| Super+Shift+F / B / N | File manager / Firefox / Neovim |
| Super+Shift+T / M | btop / Spotify (Spotify not installed) |
| Super+Shift+O | Obsidian (`appimage-run ~/Applications/Obsidian.AppImage`) |

### Windows

| Keys | Action |
| --- | --- |
| Super+W | Close window |
| Super+T | Float / tile |
| Super+F, Super+Alt+F | Fullscreen, maximize |
| Super+O, P, J | Pin on all workspaces, pseudo-tile, flip split |
| Super+arrows / Super+Shift+arrows | Focus / swap |
| Super+`-` `=` (Shift for height) | Resize |
| Super+left drag / right drag | Move / resize with the mouse |
| Super+G, Super+Alt+Tab (Shift back) | Tabbed group, next tab in group |
| Alt+Tab | Window switcher with previews (hyprshell, not in `hyprctl binds`) |

### Workspaces

| Keys | Action |
| --- | --- |
| Super+1…0 / Super+Shift+1…0 | Go to / move window to workspace 1–10 |
| Super+Tab, Super+Shift+Tab, Super+Ctrl+Tab | Next, previous, last used |
| Super+scroll | Next / previous |
| Super+S, Super+Alt+S | Show scratchpad, send window to it |

### System, clipboard, capture

| Keys | Action |
| --- | --- |
| Super+Escape | Power menu (lock, suspend, logout, reboot, shutdown) |
| Super+Ctrl+L | Lock |
| Super+Alt+Space | Settings menu |
| Super+Shift+Space | **Hide / show the top bar** |
| Super+K | Keybind cheat sheet |
| Super+Ctrl+C | Calendar |
| Super+`,` / Super+Shift+`,` | Dismiss one / all notifications |
| Super+Ctrl+N | Do Not Disturb on/off |
| Super+C / V / X | Copy / paste / cut (works in any app, like Omarchy) |
| Super+Ctrl+V | Clipboard history |
| Print / Shift+Print | Screenshot area / whole screen → **clipboard only** |
| Alt+Print / Alt+Shift+Print | Record area / whole screen (press again to stop) → `~/Videos/Recordings` |
| Super+Ctrl+Shift+Space | Theme menu |
| Super+Ctrl+Space / Super+Ctrl+W | Next wallpaper / wallpaper picker |
| Volume, mute, mic, brightness, media keys | With on-screen slider (swayosd) |

**Changed from the stock NixOS/Hyprland binds:** Super+C used to close windows and Super+V toggled floating; logout used to be Super+M. Omarchy's layout moved those.

## Window rules (`hl.window_rule`)

| Rule | Matches | Does |
| --- | --- | --- |
| `float-settings-apps` | pavucontrol, blueman, waypaper, Arrange bar (`local.arrangebar`), `floating-term` | Float, 900×600, centered |
| `calendar-popup` | `local.calendar` | Float, 780×470, centered under the bar, pinned |
| `suppress-maximize-events`, `fix-xwayland-drags`, `move-hyprland-run` | — | Hyprland's default fixes |

## Common mistakes

- Writing old `hyprland.conf` syntax (`bind = SUPER, Q, exec, kitty`) in the Lua file → config errors.
- A typo like `h1.` instead of `hl.` silently breaks everything after it (this stopped Waybar autostarting in the original file).
- `hyprctl keyword …` doesn't work with the Lua config ("unknown request"); edit the file and reload instead.
