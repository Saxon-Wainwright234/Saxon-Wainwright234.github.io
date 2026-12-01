---
title: "Login, Lock and Idle"
---

# Login, Lock and Idle

> **Sources**
> `configuration.nix` (greetd section), `dotfiles/hypr/hypridle.conf`, `dotfiles/hypr/hyprlock.conf`, `dotfiles/hypr/scripts/battery-care.sh`, and boot logs checked on 2026-11-30. Back to [NixOS Setup Index](index.html).

> **Summary**
> - **Full boot or restart → tuigreet**, a text login screen that always starts **Hyprland**.
> - **Locked or woke from sleep → hyprlock**, the wallpaper lock screen with a big clock.
> - Idle: dim at **4 min**, lock at **5**, screen off at **5½**, suspend at **15** (on battery only).

## Login screen: greetd + tuigreet

**Choice:** replaced GNOME's graphical login (GDM) with **greetd** running **tuigreet**. Lightweight, text-based, and doesn't remember "last session", so logging into GNOME once doesn't make GNOME the default.

What the tuigreet command in `configuration.nix` sets:

| Flag | Effect |
| --- | --- |
| `--time --time-format '%a %b %d  %I:%M %p'` | Clock at the top |
| `--remember` | Pre-fills my username |
| `--cmd …/start-hyprland` | **Always** starts Hyprland |
| `--asterisks` | Shows `*` while typing the password |
| `--greeting 'Welcome back'` | Greeting text |
| `--theme 'border=cyan;…'` | Cyan colors (not tied to the theme switcher) |
| `--sessions …wayland-sessions:…xsessions` | Lets **F3** pick another session (GNOME) for one login |

The `systemd.services.greetd.serviceConfig` block (`Type = "idle"`, TTY reset settings) stops boot messages from printing over the login screen.

> **Login screen vs lock screen**
> On 2026-11-30 the login screen looked "wrong" in the morning. Nothing was broken: the laptop had been **shut down**, so it showed tuigreet. When it's only **locked or asleep**, you get hyprlock instead.

## GNOME as a fallback
GNOME is still installed (`services.desktopManager.gnome.enable`). If Hyprland ever won't start, press **F3** at login and pick GNOME. GNOME also brought `gnome-calendar` and the GNOME keyring (which unlocks at login).

## Lock screen: hyprlock

- Lock with **Super+Ctrl+L**, or from the power menu (**Super+Escape**).
- Shows: blurred desktop, big clock, date, my username (`$USER`), a themed password box and battery level (read from `BAT0`).
- Colors come from the theme system: `hyprlock.conf` includes `hyprlock-colors.conf`, which `apply.sh` regenerates. See [Themes and Wallpapers](themes-and-wallpapers.html).

## Idle: hypridle

`dotfiles/hypr/hypridle.conf` (runs as a systemd user service enabled by `services.hypridle.enable`):

| After | Action |
| --- | --- |
| 4 min (240 s) | Dim screen to 20% (`brightnessctl -s set 20%`), restore on activity |
| 5 min (300 s) | Lock (`loginctl lock-session` → hyprlock) |
| 5½ min (330 s) | Screen off (DPMS) |
| 15 min (900 s) | Suspend, **only if on battery** (checks `/sys/class/power_supply/AC0/online`) |

It also locks before sleep and turns the screen back on after waking.

> **Mistake that was fixed**
> hypridle originally **never ran** because it had no config file. If idle locking ever stops, check `systemctl --user status hypridle` and that `~/.config/hypr/hypridle.conf` exists.

## Battery care

`dotfiles/hypr/scripts/battery-care.sh`, started by Hyprland at login:

- **Unplugged** → switches power profile to **power-saver**. **Plugged in** → restores the previous profile.
- Notifications at **15%** and **5%** battery.
- Uses `flock` so only one copy ever runs (an earlier `pkill`-based version could kill itself).

Power profiles can also be changed by hand from the bar: [Pop-down menus](top-bar-and-menus.html#pop-down-menus).
