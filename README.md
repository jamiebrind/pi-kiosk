# pi-kiosk

Zero-fuss fullscreen Chromium kiosk automation for Raspberry Pi OS (Wayland/`labwc` and X11).

Designed for lab displays that experience abrupt power-downs and may run on slower/low-RAM Raspberry Pis:
- Auto-launches Chromium fullscreen on boot after desktop auto-login
- Waits for network/host reachability after a power outage
- Clears Chromium crash flags & suppresses *"Restore pages?"* / keyring popups
- Auto-refreshes on a schedule (default: every 30 minutes)
- Defaults to clean Chromium restarts to flush memory leaks and recover frozen / *"Aw, Snap!"* tabs (with optional in-place `F5` mode)
- Optional display resolution override (e.g. drop a 4K TV/monitor down to 1080p or 2K/1440p to cut GPU/RAM load on slower Pis)
- Reduces microSD wear & lag by disabling Chromium disk cache

## Quick Start

On the Raspberry Pi:

```bash
git clone https://github.com/jamiebrind/pi-kiosk.git
cd pi-kiosk
./bin/setup
```

`./bin/setup` will prompt you for:
1. The target URL to display
2. Auto-refresh interval in minutes (default: `30`)
3. Refresh method (`restart` recommended for slow Pis, or in-place `f5`)
4. Display resolution (`auto`, `1080p`, `2K/1440p`, `720p`, or custom `WxH[@Hz]`)
5. Page zoom percentage (`25`–`300`, e.g. `75`, `80`, `100`, `125`; default: `100%`)
6. Incognito mode (default: `No`, so saved logins/cookies persist across reboots)
7. Boot settle delay in seconds (default: `10`)
8. Optional `raspi-config` setup (Desktop Autologin + disable Screen Blanking) and `zram-tools` install (pass `--skip-system` if you don't have `sudo`)

### Non-Interactive / Scripted Setup

You can also pass flags directly (handy over SSH across multiple lab Pis):

```bash
./bin/setup --url "https://example.com/dashboard" --refresh 30 --mode restart --resolution 1080p --zoom 80 --non-interactive
```

Run `./bin/setup --help` for all flags.

> **Tip on 4K TVs vs monitors:** Many 4K TVs advertise `1920x1080` (1080p) and `3840x2160` (4K) but **not** `2560x1440` (2K), whereas computer monitors usually support 2K. Run `./bin/diagnose` on the Pi to see the exact modes your display advertises.

> **Tip on page zoom under Wayland:** `--zoom` passes Chromium's `--force-device-scale-factor`. If your Chromium/Wayland build ignores fractional scale factors, you can press `Ctrl + -` / `Ctrl + +` inside Chromium once (it saves per-site zoom in your profile), or add `EXTRA_CHROMIUM_ARGS='--ozone-platform=x11'` in `~/.config/pi-kiosk/config`.

> **Tip on logins / keyring popups:** By default `pi-kiosk` uses Chromium's normal desktop cookie store (`PASSWORD_STORE='system'`) so existing signed-in sessions keep working. Run `~/.local/bin/pi-kiosk --login` anytime to open Chromium windowed and sign in. Only pass `--password-store basic` if your Pi shows an *"Unlock Login Keyring"* popup on boot (note: switching password stores requires signing in once under the new store).

## Updating Settings

Just re-run `./bin/setup` — your existing settings are pre-filled as defaults.

Config is stored at `~/.config/pi-kiosk/config` and logs at `~/.local/state/pi-kiosk/kiosk.log`.

## Useful Commands

| Command | Description |
| :--- | :--- |
| `./bin/setup` | Interactive setup / update URL & options |
| `./bin/diagnose` | Check power/thermal throttling (`vcgencmd`), RAM/swap, config, and recent logs |
| `./bin/uninstall` | Stop kiosk and remove autostart & installed launcher (`--purge` also deletes config/logs) |

## Daily Use

- **Exit kiosk mode locally:** Press `Alt + F4` on a connected keyboard.
- **Minimal `labwc` note:** `./bin/setup` installs `~/.config/autostart/pi-kiosk.desktop`, which works on standard Raspberry Pi OS Desktop (Wayland `labwc` and X11). If you use a stripped-down `labwc` setup without XDG autostart, remove `~/.config/autostart/pi-kiosk.desktop` and add `"$HOME/.local/bin/pi-kiosk" &` to `~/.config/labwc/autostart`.
