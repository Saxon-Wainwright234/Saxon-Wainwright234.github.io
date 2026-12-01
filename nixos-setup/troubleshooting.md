---
title: "Troubleshooting"
---

# Troubleshooting

> **Sources**
> Every problem here actually happened while setting up the system (2026-11-29 to 2026-12-01), from the Claude session log and `CLAUDE/CLAUDE_PersonalProjects.md`. General commands not used during setup are marked **(added)**. Back to [NixOS Setup Index](index.html).

> **Summary**
> First checks for almost anything: **`hyprctl configerrors`** (Hyprland), **`journalctl --user -b`** (user services), and the last change in **`git log -p -1`** inside `~/nixos-config`. Most problems so far came from three NixOS quirks: **`-wrapped` process names**, **things that only apply after a reboot or re-login**, and **downloaded binaries needing `nix-ld`**.

## Quick diagnosis commands

| Command | Tells you |
| --- | --- |
| `hyprctl configerrors` | Errors in `hyprland.lua` (empty = fine) |
| `pgrep -a waybar` | Whether the bar is running |
| `waybar` (in a terminal) | Bar errors printed live |
| `journalctl --user -b \| grep -i <name>` | Logs of user services this boot |
| `systemctl --user status hypridle` | Idle/lock service |
| `claude mcp list` | Obsidian MCP connection |
| `cliphist list` | Clipboard history, including screenshots |
| `git -C ~/nixos-config log -p -1` | What the last `nrs` changed |

## Top bar missing

| Cause | Check | Fix |
| --- | --- | --- |
| Hidden with Super+Shift+Space | Press it again | — |
| Killed at startup by the theme script's reload signal (fixed 2026-11-30) | `pgrep -a waybar` shows nothing after boot | `waybar &`. The fix in `apply.sh` skips any Waybar younger than 5 s — make sure it's still there |
| Killed at startup by battery-care's "refresh power icon" signal (fixed 2026-12-01). A refresh signal in Waybar's first ~50 ms kills it (tested) | Same as above | `battery-care.sh` now also skips Waybar younger than 5 s. **Any new script that signals Waybar must do the same** |
| Config error | Run `waybar` in a terminal | Fix the error it prints in `config.jsonc` / `style.css` |
| A typo in `hyprland.lua` stopped autostart (`h1.` instead of `hl.`) | `hyprctl configerrors` | Fix the line, `hyprctl reload` |

## Menus and icons

| Symptom | Cause | Fix |
| --- | --- | --- |
| Icons are empty boxes | Nerd Font missing, or bar started before it was installed | Check `nerd-fonts.jetbrains-mono` in `configuration.nix`; restart Waybar |
| An icon is completely blank | The icon character was lost when the file was written (happens when tools write private-use Unicode) | Re-insert it with a `\uXXXX` escape |
| Workspaces show the literal text `{name}` | A mistake in the `hyprland/workspaces` module of `config.jsonc` (fixed 2026-11-29; the exact original mistake wasn't recorded) | Compare that module with the git history: `git -C ~/nixos-config log -p -- dotfiles/waybar/config.jsonc` |
| Menus pile up / don't close on second click | `pkill -x wofi` doesn't match `.wofi-wrapped` | Use `pkill -f "^wofi --dmenu"` (in `lib.sh`) |
| Two bars stacked | Same `-wrapped` problem with Waybar | `pkill waybar; waybar &` |
| Menu runs off the right edge | x offset too small | `DROP_X` default `-35` in `lib.sh` |
| Calendar or Arrange bar does nothing | `hypr-gjs` not installed (needs `nrs`) | `nrs`; `gjs-run.sh` shows a notification if it's missing |
| Calendar closed as soon as the mouse left the clock | It closed on focus loss, and focus follows the mouse: crossing the gap under the bar focused the window behind it (confirmed 2026-12-01) | Fixed: focus-loss closing removed from `calendar.js`; close with Esc, the clock or Super+Ctrl+C |

> **Killing processes safely**
> `pkill -f <pattern>` matches **full command lines**, including the shell running the command. A broad pattern can kill your own terminal command (it happened, exit code 144). Use specific, anchored patterns like `"^wofi --dmenu"`.

## Rebuild problems

| Symptom | Cause | Fix |
| --- | --- | --- |
| `error: undefined variable 'popper-utils'` | Package name typo | Correct it (`poppler-utils`); check names on search.nixos.org |
| Change "didn't apply" (login screen, services) | Login manager changes need a **reboot** | Reboot |
| New environment variable missing | Session variables need a **log out/in** | Log out and back in |
| Can't scroll the `nrs` diff in kitty | `less` needs `--mouse` in kitty | Already fixed in `nrs` |
| System broken after rebuild | Bad config | Boot an older generation, or `sudo nixos-rebuild switch --rollback` **(added)** |

## Apps

| Symptom | Cause | Fix |
| --- | --- | --- |
| Obsidian error `Cannot read properties of undefined (reading 'origin')`, freezes after opening a PDF | nixpkgs Obsidian on Electron 45 | Use the AppImage (done) |
| Super+Shift+O does nothing | Bind still pointed at the removed `obsidian` package | Now runs `appimage-run ~/Applications/Obsidian.AppImage` |
| Claude says the Obsidian MCP failed (`ECONNREFUSED`) | Obsidian isn't open, or the cert/variable is missing | Open Obsidian; check `echo $NODE_EXTRA_CA_CERTS` and the `.crt` file; `claude mcp list` |
| Mason tools fail: `Could not start dynamically linked executable` | NixOS can't run generic Linux binaries | `programs.nix-ld.enable = true` (done) |
| Neovim "plugins don't load" | First launch still installing / lazy loading | `:Lazy`, `:Lazy sync`, restart; don't use `sudo nvim` |
| VPN: `New tunnel did not respond` | systemd-resolved off | `services.resolved.enable = true` (done), then reboot |
| Backspace/Delete add spaces over SSH | Server lacks kitty's terminfo | `kitten ssh user@host` |
| Screenshot "disappeared" | Print copies to clipboard, never saves | `cliphist list` / `cliphist decode` |

## Login and idle

| Symptom | Cause | Fix |
| --- | --- | --- |
| "Wrong" login screen in the morning | Full boot shows tuigreet; lock/sleep shows hyprlock | Nothing to fix — see [Login, Lock and Idle](login-lock-idle.html) |
| Screen never dims or locks | hypridle had no config file (fixed) | Check `~/.config/hypr/hypridle.conf` and `systemctl --user status hypridle` |
| Hyprland won't start | Config or package problem | F3 at login → GNOME, then check `hyprctl configerrors` / older generation |
| Do Not Disturb turns off a few seconds late | systemd timer slack | `AccuracySec=1s` in `dnd.sh` (done) |

## Undoing my own config edits

- **System config:** `git -C ~/nixos-config diff` to see uncommitted edits; `git checkout -- <file>` to discard them **(added)**.
- **Hyprland keybinds:** the pre-Omarchy original is `~/.config/hypr/hyprland.lua.bak`.
- **Dotfiles move:** if links ever break, run `~/nixos-config/dotfiles/link.sh`. See [Dotfiles and Backups](dotfiles-and-backups.html).
