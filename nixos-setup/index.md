---
title: "NixOS Setup: Index"
---

# NixOS Setup: Index

> **Sources**
> Written from the live system on 2026-12-01: `~/nixos-config/configuration.nix`, the dotfiles in `~/nixos-config/dotfiles/`, running-system checks (`hyprctl`, `git log`), and the Claude session notes in `CLAUDE/CLAUDE_PersonalProjects.md`. General Linux/NixOS explanations that aren't from my setup are marked **(added)**.

> **The big idea**
> I moved from **Omarchy** (Arch + Hyprland) to **NixOS** and rebuilt the Omarchy feel by hand.
> - **NixOS decides what is installed.** One file, `~/nixos-config/configuration.nix`, applied with my `nrs` command.
> - **Dotfiles decide how it looks and behaves.** Hyprland, Waybar, themes and app configs live in `~/nixos-config/dotfiles/` and are symlinked into `~/.config`.
> - **Everything is in one private git repo**, so `nrs` backs up the whole setup to GitHub every rebuild (except wallpapers and personal data).

## The machine

| | |
| --- | --- |
| Laptop | ASUS Vivobook (model X1605ZA), screen 1920×1200, display scale 1.25 |
| OS | NixOS 26.11 (pre-release build `26.11beta506`), hostname `nixos`, user `saxon` |
| Disk | `nvme0n1`: 1 GiB EFI `/boot`, 467 GiB ext4 root, 8.8 GiB swap |
| Desktop | Hyprland 0.57 (Lua config), GNOME kept as a backup session |
| Config repo | `~/nixos-config` → GitHub `nixos-config` (private). `/etc/nixos` links to it |

## How the pieces fit

```mermaid
flowchart TD
    A[configuration.nix] -->|nrs = nixos-rebuild switch| B[Installed programs + services]
    C[dotfiles/ in the repo] -->|symlinks via link.sh| D[~/.config]
    B --> E[greetd + tuigreet login]
    E --> F[Hyprland session]
    D --> F
    F --> G[Waybar top bar + menus]
    F --> H[Theme system apply.sh]
    H -->|recolors| G
    H -->|recolors| I[kitty, mako, hyprlock, swayosd, Neovim, borders]
```

## The notes

| # | Note | What's in it |
| --- | --- | --- |
| 1 | [System Config and Rebuilding](system-config.html) | `configuration.nix` section by section, every package and why, the `nrs` script, rollbacks, cleanup |
| 2 | [Login, Lock and Idle](login-lock-idle.html) | tuigreet login, Hyprland as default, GNOME fallback, hyprlock, idle timings, battery care |
| 3 | [Hyprland](hyprland.html) | Lua config layout, all keybinds, look (borders, gaps, blur), window rules, autostart, display scale |
| 4 | [Top Bar and Menus](top-bar-and-menus.html) | Waybar layout, every pop-down menu, Claude usage drawer, calendar, Arrange bar |
| 5 | [Themes and Wallpapers](themes-and-wallpapers.html) | How the theme switcher works, the 9 themes, wallpapers, colors-from-wallpaper |
| 6 | [Apps and Tools](apps-and-tools.html) | Obsidian (AppImage), Claude Code + Obsidian MCP, Neovim, kitty, Java/Python, OpenVPN, screenshots/recording/clipboard |
| 7 | [Dotfiles and Backups](dotfiles-and-backups.html) | The dotfiles folder, `link.sh`, what is and isn't backed up, setting up a new computer |
| 8 | [Troubleshooting](troubleshooting.html) | Symptom → cause → fix for every problem hit so far |

## Choices at a glance

| Choice | Picked | Instead of | Why |
| --- | --- | --- | --- |
| Config style | One `configuration.nix`, no flakes | Flakes / Home Manager | Simplest to start; can migrate later |
| Keybinds | Omarchy's defaults | Hyprland defaults | Muscle memory from Omarchy |
| Bar | Waybar + wofi pop-downs | Built-in tray apps | Omarchy-style menus for Wi-Fi, Bluetooth, power, etc. |
| Login | greetd + tuigreet | GNOME's GDM | Lightweight, always starts Hyprland, GNOME still pickable |
| Wallpaper | awww + waypaper | hyprpaper | Animated transitions and a picker |
| Colors | Own theme switcher + matugen | Fixed colors | Omarchy-like themes; "Ember" (black/orange) is current |
| Obsidian | Official AppImage | nixpkgs `obsidian` | Nix build froze after opening PDFs (Electron mismatch) |
| Backups | Dotfiles symlinked from the repo | Leaving `~/.config` alone | `nrs` now backs up the desktop too |

## Something broke? Start here

| Problem | Go to |
| --- | --- |
| Top bar missing | [Top bar missing](troubleshooting.html#top-bar-missing) |
| Rebuild failed / system won't boot right | [Undoing a bad rebuild](system-config.html#undoing-a-bad-rebuild) |
| A key does nothing | [Keybinds](hyprland.html#keybinds), or press **Super+K** for the live list |
| Menu or icon looks wrong | [Menus and icons](troubleshooting.html#menus-and-icons) |
| Colors wrong after switching theme | [How a theme is applied](themes-and-wallpapers.html#how-a-theme-is-applied) |
| New computer | [Setting up a new computer](dotfiles-and-backups.html#setting-up-a-new-computer) |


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
