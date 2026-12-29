# Architecture

Tether is a small Mac menu bar app that reconnects a Bluetooth mouse when it drops, using only the keyboard. It is plain AppKit in two Swift files with no dependencies. A static landing page lives in the same repo.

## How it runs

Mac: one universal binary, built for macOS 10.15 and later on Intel and macOS 11 and later on Apple silicon. It has no Dock icon. Control Option Command M, or opening the app again, shows a small window and reconnects at once. Return and Escape hide the window; Quit is in the menu.

Connect loop: `Mouse` in `Tether.swift` runs on a single repeating timer. Each tick it looks for a connected pointer. If one is there, it listens for the disconnect notification and checks again in 30 seconds as a backstop. If not, it calls `openConnection()` for every paired mouse or trackpad, each on its own thread because a dead address blocks for a long time, then polls for about ten seconds. After two minutes missing it slows to one attempt a minute.

Learning the mouse: Bluetooth LE mice report no device class to IOBluetooth, so Tether reads the names of connected pointing devices from the hardware registry and remembers them.

Re-pairing: if a mouse has lost its pairing and comes back under a new address, `Pairer.swift` opens Bluetooth settings and clicks Connect on the matching nearby row. This needs Accessibility permission and is tried at most five times per drop.

Web: `tether.jaybulb.com` is a set of static files with no server code.

## Files

| File | What it does |
|---|---|
| `Tether.swift` | The whole app: connect loop, drawn mouse glyphs, window, menu bar menu, global hot key |
| `Pairer.swift` | Pairs a mouse that lost its bond by driving the Bluetooth settings window |
| `build.sh` | Compiles both processor builds, joins them, writes the Info.plist, signs, installs; `release` also notarizes and publishes |
| `Tether.icon/` | Layered app icon, compiled with `actool` |
| `fonts/` | Tether Sans and Tether Display, bundled into the app |
| `scripts/gen_font.py` | Cuts those fonts from Inter and can check the checked-in copies |
| `web/index.html` | Landing page |
| `web/hero.js` | Animated scene and clickable demo of the app window |
| `web/footer-band.js` | Dithered canvas band in the footer |
| `web/privacy.html` | Privacy page |
| `brand/` | Mark, icon renders and brand notes |
| `wrangler.toml` | Serves `web/` as static assets at the site's domain |
| `.github/workflows/ci.yml` | Builds the app, checks the fonts and the page's local links |
| `.github/workflows/deploy.yml` | Manual deploy of the landing page |

## States

The window and menu bar show one of six states: connecting, connected, not responding, no mouse learned yet, Bluetooth off, and Bluetooth access denied. When Bluetooth is off, Tether turns it back on itself through a private IOBluetooth call, since there may be no mouse to do it with.

## Where data lives

The only thing saved is the list of pointer names, in the app's `UserDefaults` under `pointers`. Open at Login (macOS 13 and later) is registered with the system through `SMAppService`. The app makes no network requests.

## Build and deploy

`./build.sh` builds with `swiftc` directly, no Xcode project, and installs to `/Applications`. It signs with a Developer ID so the Bluetooth permission survives rebuilds, and refuses to install an unsigned build. `./build.sh release` notarizes the app, staples it, and publishes `Tether.zip` as a GitHub release for the version in the plist.

CI builds the app on a macOS runner and signs it ad hoc without installing. The landing page is deployed with Wrangler, either by hand or by starting the deploy workflow.
