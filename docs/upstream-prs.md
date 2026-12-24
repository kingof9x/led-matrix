# Pull requests for MidnightJava/led-matrix

Ready-to-send pull requests for [MidnightJava/led-matrix](https://github.com/MidnightJava/led-matrix),
the Linux LED Matrix system monitor this fork ports to Windows. Each one is an `upstream/...`
branch in this fork. They all sit on upstream `main` as it is now (`6c958b6`, 2026-08-24; nothing
new upstream since). On the last branch, which holds all of them, `pytest` on Linux passes 143
tests; one more (`test_monitor_shows_preview_and_reloads`) needs the PortAudio library, which
the check machine didn't have, and fails the same way on `upstream/5-fps-counter` (checked 2026-12-24).

Nothing has been sent upstream yet. The developer sends them after the tests below.

## Start with an issue

Upstream is Linux only today, and this is about 8,600 added lines over six pull requests. Before
the first pull request, open an issue so the maintainer can say whether they want Windows support
in their repository, and in how many pieces:
[Open an issue](https://github.com/MidnightJava/led-matrix/issues/new?title=Windows%20support%3F)
and paste this:

```markdown
Hi! I've ported led_mon to Windows in my fork (kingof9x/led-matrix) and have been using it daily on a Framework Laptop 16 with two LED Matrix modules. Linux keeps working as before: Linux-only imports (evdev, pulsectl, sounddevice) are only loaded on Linux, and the tests run on both Linux and Windows in CI.

What the port adds:
- Windows startup, config in %APPDATA%, panels found by USB VID/PID, shared COM port handles
- Tray icon, registered hotkeys (no keyboard hook), single instance, Inno Setup installer and a PyInstaller exe
- Equalizer via WASAPI loopback; temperatures and fans from framework_tool, Framework Control or Libre Hardware Monitor
- A layout editor window with a live preview (works on Linux too)
- New apps: CPU graph, GPU graph, disk + network, per-core CPU bars, FPS counter (Windows)

Would you like this upstream? I've split it into six pull requests that build on each other (Windows basics, layout editor, tray extras, new apps, FPS counter, temperature sources). Happy to split differently or leave the Windows-only parts out.
```

## How to send one

1. Open its **Open pull request** link below. It compares upstream `main` with the branch and
   fills in the title.
2. Paste the text from its *Description* box, tick what was tested, and click **Create pull request**.
3. The branches build on each other, and GitHub can't stack pull requests across forks. Send each
   one after the one before it is merged; until then its pull request also shows the earlier commits.

## Order

| # | Branch | What | Adds |
|---|--------|------|------|
| 1 | `upstream/1-windows` | Run on Windows: startup, tray, hotkeys, equalizer, installer, CI | +1,896 −226 |
| 2 | `upstream/2-layout-editor` | Layout editor window with live preview | +1,930 −71 |
| 3 | `upstream/3-tray-extras` | Tray extras, brightness, `--diagnose`, USB-position pinning | +1,787 −57 |
| 4 | `upstream/4-new-apps` | CPU graph, GPU graph, disk + network, every CPU core | +726 −20 |
| 5 | `upstream/5-fps-counter` | FPS counter app (Windows, PresentMon) | +565 −6 |
| 6 | `upstream/6-temperature-sources` | Temperatures and fans from Framework Control or Libre Hardware Monitor | +1,750 −44 |

Fork only, not sent upstream: making led_mon Windows-only, the GitHub Releases workflow, the
My-Framework-16-tools build hook, this fork's README and CLAUDE.md.

## Before sending

The fork's daily use already covers most of this on Windows. Still to check:

- [ ] Windows: the six items under *Things to test* in the README (temperatures, fans, *Read every*, `--diagnose`, quick check)
- [ ] Linux: the branch still runs on the Linux side (Omarchy or a live USB on the Framework 16): `python main.py`, both panels draw, keyboard shortcuts and equalizer work. Upstream users are all on Linux, so this matters most.
- [ ] Linux: the layout editor opens and *Apply* reloads the monitor (PR 2)

---

## PR 1: Windows support

[Open pull request](https://github.com/MidnightJava/led-matrix/compare/main...kingof9x:led-matrix:upstream/1-windows?expand=1&title=Windows%20support)

**Title:** Windows support

**Description:**

```markdown
Runs led_mon on Windows as well as Linux (see #<issue number>). Linux behaviour doesn't change: Linux-only imports (evdev, pulsectl, sounddevice) are only loaded on Linux, and the dependencies are split per platform with environment markers.

**Startup and devices**
- Panels are found by USB VID/PID (0x32AC/0x0020) as well as by name; a missing USB location is handled. Optional `left-port` / `right-port` config keys.
- One shared serial handle per port on Windows, where COM ports are exclusive.
- Config and `.env` in `%APPDATA%\led_mon` (default config copied on first run), rotating log in `%LOCALAPPDATA%\led_mon`.
- Plugin and snapshot paths resolve from the PyInstaller bundle when frozen; weather timers are daemon threads so the process can exit.

**Windows features**
- Windowless tray icon: Identify panels, Next app, Freeze app switching, Open config folder, Open log, Reload config, Quit. Single instance (named mutex); `--no-tray` runs in the console.
- Shortcuts are registered with `RegisterHotKey` (Ctrl+Alt+Shift+I/N/F/U) instead of a system-wide keyboard hook, which antivirus scanners flag as a keylogger. Linux keeps evdev/pynput.
- Equalizer captures the default output with WASAPI loopback (follows a switch to headphones); temperatures and fans from `framework_tool --thermal`.

**Build and CI**
- `led_mon.spec` builds a one-dir build or a single portable exe (`LED_MON_ONEFILE=1`) on both platforms; UPX off and version info set to avoid antivirus false alarms.
- Inno Setup installer: per-user install, Start menu shortcut, start at login, uninstaller.
- `.github/workflows/windows.yml`: tests on Linux and Windows, then builds the exe and installer (compiling PyInstaller's launcher from source) and attaches them to `v*` releases.
- Tests (no hardware needed) for panel discovery, config paths, framework_tool parsing, shared serial handles, hotkeys. README section for Windows.

Testing:
- [ ] Windows 11, Framework Laptop 16, two LED Matrix modules: daily use
- [ ] Linux: both panels draw, shortcuts and equalizer work as before
```

---

## PR 2: Layout editor

Send after PR 1 is merged.

[Open pull request](https://github.com/MidnightJava/led-matrix/compare/main...kingof9x:led-matrix:upstream/2-layout-editor?expand=1&title=Add%20a%20layout%20editor%20window%20for%20placing%20apps%20on%20the%20panels)

**Title:** Add a layout editor window for placing apps on the panels

**Description:**

```markdown
Builds on #<PR 1 number>.

A window (`--edit-layout`, the tray's *Edit layout*, or a Start menu shortcut) that shows each panel as a list of pages, each with one whole-panel app or a top and a bottom app. Apps are dragged from a list onto the panels, settings are edited in a form, and the panel pictures are a live preview drawn with the monitor's own drawing code.

- *Apply* writes `config-local.yaml` (keeping a `.bak`) with the top and bottom quadrant lists in step, and tells the running monitor to reload.
- *Send preview* shows the preview on the panels for 30 seconds, through the running monitor or straight to the ports when it isn't running.
- The monitor listens on a per-user control channel (named pipe with a key file) for status, reload, preview, resume and identify requests.
- Per-panel drawing moves to `led_mon/rendering.py` so the monitor and the preview share it. App durations are kept per quadrant, so the same app can have a different duration top and bottom.
- Tests for the editor, layout files and control channel.

Testing:
- [ ] Windows: drag apps, Apply, the monitor reloads; Send preview
- [ ] Linux: the editor opens, Apply reloads the monitor
```

---

## PR 3: Tray extras, brightness, diagnose and USB-position pinning

Send after PR 2 is merged.

[Open pull request](https://github.com/MidnightJava/led-matrix/compare/main...kingof9x:led-matrix:upstream/3-tray-extras?expand=1&title=Tray%20extras%2C%20brightness%20setting%2C%20--diagnose%20and%20USB-position%20pinning)

**Title:** Tray extras, brightness setting, --diagnose and USB-position pinning

**Description:**

```markdown
Builds on #<PR 2 number>.

- **Tray (Windows):** Stop/Start animation (turns the panels off and greys the icon), Open Hardware Monitor / Open Framework Control when found, *Start with Windows* checkbox (the installer only sets it on a first install, so updates keep the user's choice), left click opens the menu.
- **Brightness setting:** follow the screen (as before) or a fixed level, saved in `settings.json`, with a slider from the tray and in the layout editor. Linux keeps following the screen by default.
- **Quit** turns the panels dark instead of leaving the last frame lit.
- **`--diagnose`** prints the serial ports (USB location and id), which panels would be left and right, and which helper apps were found. Opens no ports, so it works while the monitor runs.
- **`left-location` / `right-location`** pin a panel to its USB position, which stays the same when Windows renumbers COM ports. The editor's Port boxes show "COM4 (USB 1-4.2)".
- **Ready-made layouts** menu in the editor with a classic monitor layout.

Testing:
- [ ] Windows: each tray item, brightness slider, `--diagnose`, pinning survives a COM port renumber
- [ ] Linux: brightness still follows the screen; `--diagnose` lists the panels
```

---

## PR 4: New apps

Send after PR 3 is merged.

[Open pull request](https://github.com/MidnightJava/led-matrix/compare/main...kingof9x:led-matrix:upstream/4-new-apps?expand=1&title=Add%20CPU%20graph%2C%20GPU%20graph%20and%20disk%20%2B%20network%20apps%3B%20show%20every%20CPU%20core)

**Title:** Add CPU graph, GPU graph and disk + network apps; show every CPU core

**Description:**

```markdown
Builds on #<PR 3 number>.

- `cpu-graph`: overall CPU use as a scrolling half-panel graph.
- `gpu-graph`: overall GPU use (Task Manager's GPU engine counters on Windows, amdgpu sysfs or nvidia-smi on Linux), with a GPU picker in the layout editor.
- `disk-net`: disk and network bars together in one half panel.
- `cpu`: groups threads by the real core topology instead of assuming 2 per core, and draws a bar per core when there are more than eight.
- Base apps ignore extra args such as `border: false` instead of failing.

Testing:
- [ ] Windows: each new app draws and moves with load
- [ ] Linux: `gpu-graph` on the Framework 16's AMD GPU; `cpu` bars match the cores
```

---

## PR 5: FPS counter

Send after PR 4 is merged.

[Open pull request](https://github.com/MidnightJava/led-matrix/compare/main...kingof9x:led-matrix:upstream/5-fps-counter?expand=1&title=Add%20an%20FPS%20counter%20app%20%28Windows%2C%20using%20Intel%27s%20PresentMon%29)

**Title:** Add an FPS counter app (Windows, using Intel's PresentMon)

**Description:**

```markdown
Builds on #<PR 4 number>.

The `fps` app shows a game's frames per second as digits with a graph of the last few seconds, following the app in front or one picked by exe name. PresentMon runs only while the app is shown and is tied to led_mon's lifetime. The installer bundles PresentMon.exe; the README explains the one-time *Performance Log Users* setup Windows needs. Windows only; on Linux the app shows "not available".

Testing:
- [ ] Windows: FPS shows for a running game and follows the app in front
```

---

## PR 6: Temperature and fan sources

Send after PR 5 is merged.

[Open pull request](https://github.com/MidnightJava/led-matrix/compare/main...kingof9x:led-matrix:upstream/6-temperature-sources?expand=1&title=Temperatures%20and%20fans%3A%20read%20from%20Framework%20Control%20or%20Libre%20Hardware%20Monitor)

**Title:** Temperatures and fans: read from Framework Control or Libre Hardware Monitor

**Description:**

```markdown
Builds on #<PR 5 number>.

On Windows `framework_tool` needs admin rights, so the Temperatures and Fans apps were empty for normal users.

- They now read from Framework Control's local service first, then Libre Hardware Monitor (WMI), then `framework_tool`, or from one chosen source.
- The source and how often to read are in the apps' settings in the layout editor (`sensor_source` and `sensor_refresh_seconds` in `settings.json`); the editor shows where readings come from.
- The Temperatures app shows three chosen sensors as numbers, in C or F.
- `--diagnose` lists the sources and sensors; CI checks the built exe against stand-ins for Framework Control, Libre Hardware Monitor and framework_tool.

Testing:
- [ ] Windows: three numbers with each *Read from* choice; sensor picks and C/F; fans follow fan speed; *Read every*
- [ ] Linux: temperatures and fans still come from framework_tool as before
```
