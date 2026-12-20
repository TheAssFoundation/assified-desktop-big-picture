# Assified Desktop Big Picture

Launch Steam in a fullscreen Gamescope window on the Linux desktop you already have open. Get a Steam Deck-style controller interface, MangoApp performance metrics and an FPS counter. Finish playing and go straight back to your open apps. No separate gaming login, autologin changes or trip through the display manager required.

## Arch Linux and CachyOS

Install [assified-desktop-big-picture from the AUR](https://aur.archlinux.org/packages/assified-desktop-big-picture). Enable multilib for native Steam. Review the package files before building as a regular user.

```sh
git clone https://aur.archlinux.org/assified-desktop-big-picture.git
cd assified-desktop-big-picture
makepkg -si
```

Open **Gamescope Desktop** in your app menu. The installed launcher keeps its original name. Run `gamescope-desktop --check` for a command preview or `gamescope-desktop --quick` for the saved profile. Older user-local copies in `~/.local/bin` and `~/.local/share/applications` can take precedence. Use `/usr/bin/gamescope-desktop` to select this package explicitly.

Choose the resolution, refresh rate and backend. Toggle HDR, variable refresh, cursor grab and reopening desktop Steam. The launcher checks Gamescope flags and warns before restarting an existing Steam client. Save your game and let cloud sync finish first. Diagnostics and local logs are available from the window. Review logs for personal information before sharing.

### Tested Wayland profile

```sh
gamescope --backend wayland -f -e -W 3840 -H 2160 -w 3840 -h 2160 -r 120 --hdr-enabled --adaptive-sync --force-grab-cursor --mangoapp -- /usr/bin/steam -gamepadui -steamos3
```

The maintainer observed the metrics, working FPS counter and clean return via **Power → Switch to Desktop** on CachyOS with KDE Wayland and Steam Jupiter. Steam builds can differ. The nested refresh target does not set the physical display mode. HDR and VRR depend on the game, compositor, driver and display. The command is assembled in `session.py` under `build_command`.

### Returning to your desktop

- Steam's **Switch to Desktop** can reach a private `steamos-session-select` hook on the nested PATH. It asks the launcher to shut Steam down. Steam builds that call a system service or absolute helper path can bypass this hook. The package leaves system session helpers alone.
- The launcher's **Return to desktop** button uses the launcher's shutdown checks.
- **Return to Desktop (Gamescope)** and `gamescope-desktop-exit` run `pkill steam` directly. This sends SIGTERM to all matching processes you can signal, including ordinary Steam and potentially its helpers. Save first. Never run this shortcut as root.
- **Switch Desktop** is a separate, optional session switcher. It can take you to the login screen. You do not need it to leave Big Picture.

MIT licensed. Built on [Gamescope](https://github.com/ValveSoftware/gamescope), [Steam](https://store.steampowered.com/), [MangoHud](https://github.com/flightlessmango/MangoHud) and PyQt. Independent community launcher. Steam and Gamescope are installed separately by the package manager.

## GitHub metrics

[![TheAssFoundation GitHub metrics](https://raw.githubusercontent.com/TheAssFoundation/ass-reconnect/refs/heads/metrics/metrics.svg)](https://github.com/TheAssFoundation)
