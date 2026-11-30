<div align="center">

# 🖐️ Gesturify

**Make your touchpad do more: 3- and 4-finger swipes for GNOME.**

Bind 3- and 4-finger touchpad swipes to actions like show desktop, workspace switching and custom commands, for GNOME Shell on Wayland.

![GNOME Shell](https://img.shields.io/badge/GNOME%20Shell-50--51-4a86cf?logo=gnome&logoColor=white)
![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)
![Wayland](https://img.shields.io/badge/Wayland-only-ffbc00)
![Tests](https://img.shields.io/badge/tests-unit%20%2B%20integration-brightgreen)

<img src="docs/screenshots/preferences.png" alt="Gesturify preferences" width="420">
<img src="docs/screenshots/details.png" alt="Gesturify details page" width="420">

</div>

## ✨ Features

- 3- and 4-finger swipes in all four directions (up / down / left / right)
- Per-gesture actions, configured from a native GTK4/libadwaita preferences window
- Adjustable swipe threshold
- Native GNOME gestures keep working for any finger count you leave untouched
- Built-in **Details** page explaining version, behavior and available actions

## 🎯 Actions

| Action | What it does |
| --- | --- |
| Show desktop | Minimizes the windows on the current workspace; swiping again restores them |
| Previous / Next workspace | Switches workspace |
| Toggle overview | Opens/closes the Activities overview |
| Show app grid | Opens the applications grid |
| Run custom command | Runs any shell command you type |
| Do nothing | Leaves the gesture unbound |

**Default:** 4-finger swipe down → Show desktop. Everything else is unbound.

## 📦 Installation

Install the published extension from the [GNOME Extensions website](https://extensions.gnome.org/extension/11785/gesturify/)
or find **Gesturify** in the GNOME Extension Manager app.

### Install a local build

From a checkout of this repository, run:
```bash
git clone https://github.com/gianlucasquarcia/Gesturify.git && cd Gesturify
make install
# Log out and back in (Wayland), then enable it:
gnome-extensions enable gesturify@gianlucasquarcia.github.io
```

`make install` copies the local build to `~/.local/share/gnome-shell/extensions`. Alternatively, create and install a
local package with `make pack` followed by
`gnome-extensions install --force gesturify@gianlucasquarcia.github.io.shell-extension.zip`.
Open settings with `gnome-extensions prefs gesturify@gianlucasquarcia.github.io` or from the Extensions app.

## ⚠️ Notes & limitations

- **Wayland only** – touchpad swipe events aren't available on X11.
- If a finger count has **any** action bound, this extension captures **all** its swipes
  (overriding GNOME's native gesture for that count). Counts with every direction on
  "Do nothing" stay native.
- Metadata declares support for GNOME Shell 50 and 51. Only GNOME Shell 50 has been tested so far.
- **Custom commands** are run as your user with the text you enter in the settings (nothing is
  downloaded or run without you configuring it). Only enter commands you trust.
- The Extension Manager app's *Details* button queries extensions.gnome.org and shows an error
  for extensions that aren't published there. Use Gesturify's own Details page instead.

## 🧪 Tests

- `npm test` – unit tests (Node ≥ 20, no dependencies). GJS/Shell modules are mocked via
  `tests/loader.mjs` and `tests/mocks/`; covers the engine, actions, `extension.js`, `prefs.js`
  and the GSettings schema (needs `gjs` and `glib-compile-schemas`).
- `npm run test:integration` – runs the real extension in an isolated headless GNOME Shell with
  real Wayland windows (needs `gnome-shell`, `dbus-daemon`, `gnome-text-editor`). Touchpad events
  are synthesized by a test-only helper extension; your settings are untouched.

## 🤝 Contributing

Issues and pull requests are welcome. Please run `npm test` (and `npm run test:integration` if you touch
gesture handling) before opening a PR.

## 📄 License

[GPL-3.0-or-later](LICENSE) © 2026 [Gianluca Squarcia](https://github.com/gianlucasquarcia)
