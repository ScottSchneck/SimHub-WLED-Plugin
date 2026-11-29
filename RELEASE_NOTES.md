# Release Notes — v0.1.0-beta1

> **Beta release.** Core functionality is complete and working, but this is the first public release. Expect rough edges. Please report bugs via [GitHub Issues](../../issues).

---

## What is this?

WLED SimHub Plugin lets you drive [WLED](https://kno.wled.ge/)-powered LED strips directly from [SimHub](https://www.simhubdash.com/) telemetry. Write formula-based rules — "when RPM > 7500, sweep the shift light strip red" — and the plugin translates live game data into light in real time, at up to 60 FPS.

---

## What's in this release

### Core engine

- **Multi-device support** — connect and drive any number of WLED devices simultaneously; each device has its own independent rule evaluation
- **Network (UDP) and Serial** connection modes configurable per device; UDP uses the WARLS/DRGB binary protocol; Serial uses the same protocol over a COM port at configurable baud rate
- **Physics-aware serial throttle** — frame pacing is calculated from the actual baud rate and LED count to avoid overrunning the ESP32's interrupt window
- **~60 FPS render loop** on a high-priority background thread, decoupled from SimHub's data update rate
- **Live test flash** — hold the Test button to light every pixel on a device without being in a session

### Profile system

- **Unlimited profiles** — each profile stores a complete set of rules for every device
- **Auto-activation** — SimHub detects the current game (and optionally car) and switches to the best-matching profile automatically; falls back to "Any game" profiles
- **Profile management** — create, edit, clone, and delete profiles; clone copies all rules across all devices

### Rules and formulas

- **Formula engine** — any SimHub telemetry property wrapped in `[Brackets]` can be used in a trigger condition; full arithmetic and comparison operators supported via SimHub's expression evaluator
- **Autocomplete** — typing `[` in any formula field opens a live-filtered property picker
- **First-match-wins evaluation** — rules are evaluated top to bottom; the first matching rule fires for that frame
- **Drag-to-reorder** — rules can be reordered by dragging the `⋮⋮` handle
- **Clone rule to another device** — copies a rule (including all segments and colours) to any other configured device in one click
- **Undo rule deletion** — removing a rule shows a snackbar with a 3-second Undo window before the deletion is committed to disk

### LED segments and colours

- **Multiple segments per rule** — each rule can target several independent LED ranges on the strip; add or remove segments inline without leaving the rule card
- **Per-segment colours** — every segment has its own idle colour, primary colour, and additional colours (Colour 2 for Alternate/RPM Sweep; Colour 3 for RPM Sweep)
- **Live strip preview** — an 8 px LED strip preview at the bottom of each rule card renders every segment in its actual primary colour against the idle background

### Animation types

| Type | Description |
|---|---|
| **Solid** | Fills the segment with the primary colour |
| **Flash** | Strobes between primary and idle at a configurable speed (ms) |
| **Alternate** | Oscillates between primary and Colour 2 on alternating pixels |
| **Bar Fill** | Fills the segment proportionally to a telemetry value (e.g. throttle, brake, fuel) |
| **RPM Sweep** | Three-zone colour sweep (Colours 1 / 2 / 3) driven by a value with configurable zone thresholds |
| **Chase** | A moving window of lit pixels driven by a value, with configurable window size |

All animation types work independently on each segment within the same rule.

### WLED preset passthrough

Toggle **Trigger WLED Preset** on a rule to send a preset ID to the device via the JSON API instead of driving the LEDs directly — useful for complex animations already stored on the controller.

### UI

- Material Design dark theme built directly into SimHub's settings panel
- Animated rule card expand/collapse
- Live "firing" highlight — rule cards show a green tonal surface while their condition is active in-session
- Snackbar notifications for all destructive or significant actions
- Confirmation dialog before deleting a device (cannot be undone; removes all rules across all profiles)

---

## Installation

1. Download `WledSimhubPlugin.dll` from the release assets.
2. Copy it into your SimHub installation folder (same folder as `SimHub.exe`).
3. Start SimHub and accept the plugin when prompted.
4. Open **SimHub → Additional Plugins → WLED SimHub Plugin**.

**Requirements:** SimHub 9.x or later · .NET Framework 4.8 (included with Windows 10/11) · WLED device with UDP or Serial support

---

## Known limitations / beta caveats

- **No import/export** — rules and profiles are stored in SimHub's common settings file; there is no standalone export yet
- **Single active rule per device per frame** — each device fires at most one rule at a time (first match wins); layering multiple rules on overlapping pixel ranges is not supported
- **Color picker is the OS dialog** — no custom color picker; uses the standard Windows color dialog
- **No brightness control** — overall brightness must be set on the WLED device itself; the plugin sends full-brightness RGB values
- **Serial reconnect delay** — if a serial device disconnects, the plugin retries every 5 seconds

---

## Building from source

See [README.md](README.md#building-from-source).

---

## Feedback

Please open a [GitHub Issue](../../issues) for bugs, crashes, or feature requests. Include your SimHub version, connection type (Network/Serial), and steps to reproduce.
