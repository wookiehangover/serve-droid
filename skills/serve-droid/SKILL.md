---
name: serve-droid
description: Start or reuse this project's Android emulator with serve-droid, show it live in a browser, and drive it (tap by text, type, wait, screenshot, install APKs, reset state, record and replay). Use when the user asks to see, try, show or test an Android app, build or APK in an emulator, wants an Android device preview, or says serve-droid or android-emu. Docker on Linux, a native emulator on macOS and Windows. Not for physical devices or the iOS simulator.
---

# serve-droid

`npx serve-droid` starts (or reuses) one emulator per Git checkout, waits for
Android, and prints a browser URL. Every action below goes through the same
CLI, so no MCP setup is needed. Do not rebuild these steps with `docker`,
`emulator` or `adb`.

## Start

```bash
npx serve-droid [--apk PATH] [--device "Pixel C"] [--android 15] [--token] [--host IP]
```

- Use a 15-minute command timeout. A reused emulator returns in seconds; a first
  run on Linux builds the image (several minutes) and boots (1–3 minutes).
  Progress goes to stderr. Piped, stdout is only the URL; `--json` prints every URL.
- Defaults: Samsung Galaxy S10, Android 16, loopback only, a free port.
  `--device` and `--android` are Linux only. On macOS and Windows the CLI boots
  the AVD named `serve-droid` (or attaches to a running emulator with `--serial`).
- `--apk` installs over any existing copy (data kept). Run the same command again
  to install a new build on the running emulator.
- An emulator keeps its device and Android version for life. For another one,
  add `--name NAME` (a second emulator) or `rm` this one first. To change
  `--host`, `--port` or `--token`, `stop` it and start again.
- On failure, run `npx serve-droid doctor` and follow its `Fix:` lines. Show
  `npx serve-droid logs` if that does not explain it.

## Show it

1. Open the printed URL in a browser tab if you have browser tools; otherwise
   give the user the URL. The page has live video, touch, keys, and a device
   panel (clipboard, apps, snapshots, network, location, logcat, event log).
2. To show a still, save it outside the repository:
   `npx serve-droid screenshot "$TMPDIR/screen.png"`. With no path it writes
   into the current directory.

## Drive it

Work from the UI tree, not from pixels. Each action takes `--name NAME` or
`--url URL` when the emulator is not this checkout's, and `--json` for output
you parse.

1. `npx serve-droid ui` lists the visible nodes that have a label or an action:
   center point, class, text, description, id and state flags such as
   `[clickable,checkable,checked]`.
2. Act by selector: `tap --text "Sign in"`, `tap --id com.example:id/next`,
   `tap --desc "Navigate up"`. Text matches substrings; add `--exact` when a
   longer label or body text also matches, or `--index N` to pick one of several.
   Add `--duration 800` for a long press. Use `tap X Y` only when nothing has a
   usable label.
3. Type into the focused field: `type "hello"`, then `key Enter`.
   Keys: `home`, `back`, `recents`, `Enter`, `Tab`, `ArrowDown`, `Power`.
4. After each action, wait for something that only the next screen shows:
   `wait --text "Welcome" --timeout 10000`, or `--gone` for something that should
   disappear. `wait` and `find` exit 1 when nothing matches.
5. A toggle keeps its label in both states, so waiting for the label proves
   nothing. Run `ui` and check that the switch or checkbox next to the label
   now has `checked` in its flags.
6. Other inputs: `swipe up`, `open https://… | myapp://path`, `launch PACKAGE`
   (`launch com.android.settings` for system Settings),
   `geo LAT LNG`, `network --airplane on`, `sms NUMBER TEXT`, `call NUMBER`.
   Run `npx serve-droid --help` for the full list.

Take a screenshot to confirm a visual result or to show the user, not after
every step.

## Clean state

- `snapshot save clean` once the app is set up; `snapshot load clean` before
  each run. Loading takes a few seconds.
- `app clear PACKAGE` resets one app's data. `app stop PACKAGE` force-stops it.

## Record and replay

The emulator logs every action from the CLI, API, MCP and the browser page.
`npx serve-droid events --export flow.json` saves it as a script, and
`npx serve-droid replay flow.json` plays it back (`--speed 2` is faster).
APK installs are left out of exported scripts.

## Remote viewing

The default URL is loopback only. To view from another device, stop the
emulator, then start it with `--host <this machine's LAN or Tailscale IP>
--token` and share the printed URL, which carries the token. `npx serve-droid
hub --token` puts every running emulator on one page and one port.
Without `--token`, anyone who can reach the port controls the emulator.

## Agents with MCP

`claude mcp add android -- npx serve-droid mcp --start` exposes the same
actions as MCP tools (`tap`, `find_elements`, `wait_for`, `get_screen`,
`install_apk`, …). Prefer them when they are already configured; the workflow
above stays the same.

## Stop and clean up

- `npx serve-droid stop` shuts the emulator down and keeps its apps and data
  for the next start. Piped, it prints nothing on success; its exit code tells. Each running emulator uses about 4 GB of memory, so stop
  it when the user is done.
- `npx serve-droid rm` also deletes its data (asks first; `-y` skips that).
- `npx serve-droid ls` lists running emulators and their URLs.

## Handoff

Tell the user the device and Android version, what you installed, and whether
the emulator is still running. If it is, give the URL, say whether it has a
token, and say that it keeps running until stopped.
