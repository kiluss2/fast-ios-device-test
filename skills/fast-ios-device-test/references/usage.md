# Usage reference

## Prerequisites

- The iPhone is trusted and available through Xcode/CoreDevice.
- Developer Mode is enabled.
- The device OS satisfies the app deployment target.
- Development signing and provisioning already work in Xcode.

## Common commands

Run a generated or user-provided Simulator UI flow with automatic app freshness checking:

```bash
scripts/fast_ui.py /absolute/path/to/task-flow.json
```

Fastest repeat when the cached app definitely matches current source:

```bash
scripts/fast_ui.py /absolute/path/to/task-flow.json --reuse-app
```

Refresh the cached app once before fanning flows out to several simulators:

```bash
scripts/fast_ui.py /absolute/path/to/any-flow.json --build-only   # prints READY
```

The app is built once per DerivedData, not per simulator: the fingerprint
excludes the simulator UDID, and a file lock in DerivedData serializes
concurrent builds. Flows running in parallel on different simulators should
all pass `--reuse-app`. Artifacts land in
`<artifacts-root>/<task>/<timestamp>-<udid8>-<pid>/`, so parallel runs never
overwrite each other.

`--record` captures the simulator screen (`simctl io recordVideo`) and re-encodes it at
review quality: H.264 MP4, long side 960 px, ~800 kbit/s, so a 20 s clip is 0.5–2 MB
and plays in any browser or PR attachment. The re-encode only replaces the recording when
it succeeded and came out smaller (`FAST_VIDEO_LONG_SIDE=0` keeps the original). On
PASS the clip becomes `<artifacts-root>/<task>/final.mp4` (`final-<session>.mp4`
when `--session` is set, so two sessions never overwrite each other) and every
older clip of that task is deleted; on FAIL the clip stays as `run.mp4` in that
run's folder. The artifacts root defaults to `~/Library/Caches/fast-ios-device-test/artifacts/<project>-<hash>/fast-ui`
(outside the project, so the repo collects nothing and needs no ignore rule), which
is scratch space: pass `--artifacts-root <dir>` (or `FAST_UI_ROOT`) to keep runs,
screenshots and videos somewhere durable, e.g. the QA report folder, and set
`FAST_UI_KEEP_DAYS=0` there. Every run on the default root first prunes every project's runs untouched for 3 days
(`FAST_UI_KEEP_DAYS` overrides; `0` disables), then deletes the oldest runs until the whole
artifacts home fits `FAST_ARTIFACTS_MAX_MB` (2048; `0` disables) and prints one `NOTE` line on
stderr only when the cap deleted something. A root set with `--artifacts-root` is only age-pruned.
`fastDeviceTest` shares the same home and rules. By hand: `fastSimulatorTest clean` or
`fastDeviceTest clean` lists size per project; `--all`, `--days N`, `--project TEXT` delete,
`--dry-run` previews. Only run folders and `final[-<session>].mp4` inside a home the tool created (marker file; never your home
folder or a parent of it) are
deleted, never a run written to in the last 30 minutes (`FAST_ARTIFACTS_PROTECT_MIN`), never a
symlink. `FAST_UI_KEEP_DAYS` applies to every project in the home. A PASS run filed as evidence
(below) in the default root keeps only its `metrics.json`.
`--session <name>` (or `FAST_UI_SESSION`) tags `metrics.json`;
`scripts/fast_ui_report.py --root <artifacts-root> --session <name>`
(launcher `fastUIReport`) collates every tagged run into a flow × simulator
table; `--since YYYYmmdd-HHMMSS` works without tags; `--json` for raw cells.

The engine boots the simulator (`simctl bootstatus -b`) before building, so a
shut-down device fails in seconds instead of after a full build.

At the end of the work, give the Mac its memory back:

```bash
scripts/fast_ui.py shutdown                      # every booted simulator
scripts/fast_ui.py shutdown --simulator <udid>   # only this one
```

It ends a recorder left running first and prints `SHUTDOWN simulators=<name (udid)>, …`
(`SHUTDOWN none booted` when there was nothing to do).

The runner prints one PASS/FAIL line and stores screenshots, failure hierarchy,
and per-step timings under `<artifacts-root>/<task>/<timestamp>/`. Add `--json`
only when full machine-readable results are needed.

## Dynamic UI flow format

A flow contains app/build configuration, fresh-install state, and an ordered
list of generic actions. Feature-specific labels belong only in flow files.

Supported actions:

- `wait`: wait for a selector.
- `pause`: hold for `seconds` without touching the UI.
- `wait_absent`: wait until nothing matches the selector (a popup closed, a
  sheet dismissed); fails if it is still there at `timeout`.
- `assert_absent`: poll for `seconds` and fail the moment the selector appears.
  This is how a "must NOT show" case is proven — never infer absence from a tap
  that happens to succeed (a full-screen cover can leave the tab bar tappable).
- `tap_label`: accessibility tap; resolves the selector through the same polling
  loop as `wait`, so a permission alert that appears between actions is dismissed
  instead of swallowing the tap. Pass `optional: true` to skip that resolution and
  tolerate a missing control. Unless the screen has been still for 1 s since the last action,
  it checks the control stopped moving before tapping, so a tab on a sheet still sliding in is hit
  where it lands: on the Simulator one read at the control's point (about 0.4 s), and only when that
  shows another element the screen is read again until the frame agrees (up to 1.5 s).
- `tap_point`: tap a declared coordinate.
- `set_switch`: `on` `true`/`false` on the switch a selector names (a caption with the same label
  is skipped). It touches only when the value differs, waits until the switch reads the new value
  and returns `toggled`. A wide SwiftUI Toggle row is touched near its trailing edge. On the
  Simulator the touch is held 0.3 s (the iOS 27 switch ignores a shorter one) and sent once more
  when the switch has not moved after 2 s (a touch AXe sends on a loaded Mac is sometimes lost).
- `assert_value`: the selector's top-left match (the first one that has the attribute, since a
  row's container often shares the control's id) with `equals`, `not_equals`, `contains` or
  `matches` (a regex) on its `value` (default) or `"attribute": "label"`. Polled until `timeout`;
  the FAIL line says what it read and from which element type.
- `assert_count`: the number of on-screen nodes a selector matches (one per box, nested copies
  count once) against `count`, `min` and/or `max`; `count: 0` proves a list is empty. Returns `count`.
- `tap_alert`: taps `button` inside an alert. `"system": true` takes only a system alert (a
  permission prompt) and never the app's own alert or a same-named button in the app's layout;
  `"optional": true` returns `skipped` when no such alert comes (a prompt iOS did not show again).
  A button that `optional_permission_labels` already pressed is reported as `auto_tapped`.
- `dismiss_keyboard`: taps the app's own `button` (a toolbar `Done`) when named, else sends
  Return (up to three times; the first can be spent on an autocorrect suggestion). On a Simulator
  showing no software keyboard (the Mac keyboard is connected) it only sends Return.
- `pull_to_refresh`: drags from a quarter to three quarters down the screen, or down the element
  a selector names (a list), then holds 1 s for the refresh to start.
- `long_press`: hold for `duration` seconds (default 1) on a selector, resolved as `tap_label`
  resolves it, or on `x`/`y`: a context menu, or a Home Screen widget's `Edit Widget`.
- `double_tap`: two taps on a selector or `x`/`y` (zoom a photo, like a post).
- `drag`: one finger from `from` to `to`, each `[x, y]` or a selector (the first match, top-left
  first). It rests `hold` seconds on `from` first (default 0.6; `0` drags at once), which a drag
  and drop or a list reorder needs; `duration` is the move (on the iPhone, XCUITest's own speed
  when it is left out). `edge_swipe` takes `duration` the same way.
- `edge_swipe`: from one point inside `edge` (`left`, `right`, `top`, `bottom`), `at` (0–1, default
  0.5) along it, `distance` (0–1, default 0.8; a back swipe that stops at half the screen springs back) of
  the screen inward: back swipe (`left`), Control
  Center (`top`, `at` 0.9), Notification Center (`top`, `at` 0.3), home (`bottom`).
- `press_key`: `key` `delete`, `return`, `tab`, `escape`, `space`, `up`, `down`, `left` or `right`,
  `count` times.
- `key_combo`: `key` (one letter or digit, or a `press_key` name) held with `modifiers`, a list of
  `command`, `shift`, `option`, `control`: `{"type": "key_combo", "key": "a", "modifiers":
  ["command"]}` selects all in a field; iPad and hardware-keyboard shortcuts.
- `clear_text`: taps the text field a selector names (a caption with the same label is skipped;
  else the first text field on screen) near its trailing edge, selects all and deletes. The
  iPhone fails if text is left; the Simulator, where AXe shows a placeholder as the value,
  returns what the field shows afterwards as `value`.
- On the iPhone, `type_text`, `press_key`, `key_combo` and `clear_text` need a focused field and
  say so otherwise (XCUITest would end the runner).
- Simulator edge swipes, measured on iOS 26.5: back (`left`), Control Center (`top`, `at` 0.9) and
  the lock screen's swipe up (`bottom`) work; Notification Center never opens; go home with
  `press_button` `home`, since a `bottom` swipe with the keyboard up stays in the app and on the
  Home Screen it can start icon editing.
- `press_button` `home` on the Simulator holds the press 0.3 s and launches SpringBoard beside
  it (about 0.6 s in all). iOS 27.0 ignores AXe's default press, and a busy Mac needs a longer
  hold: 0.1 s landed on a quiet Mac and never on a busy one, 0.15 s once in six, 0.2 s and 0.3 s
  every time (2026-11-23, iPhone 17 Pro, iOS 27.0 and 26.5, AXe 1.8.0). Launching SpringBoard
  alone is quicker (0.2–0.4 s) but missed 3 of 10 on iOS 26.5; in icon editing it changes nothing.
- `press_button`: `home` (it does not close an open Control Center; `edge_swipe` `bottom` does;
  on the iPhone the next steps act on SpringBoard until an action names another `app`);
  `siri` (on the iPhone with the request as `text`, which the screen map never keeps);
  `lock` on the Simulator only (a locked iPhone needs its passcode, so it locks only at the end,
  with `fastDeviceTest lock`; a second `lock` wakes the
  Simulator on its lock screen and `edge_swipe` `bottom` unlocks it); `volume_up` /
  `volume_down` on the iPhone only.
- `set_slider`: the slider matched by `id` or `label` (required on both engines) to `value` from
  0 to 1. On the iPhone it
  lands within a few percent (0.7 read back 73 %). On the Simulator AXe refuses a slider whose
  selector matches two nested elements, which SwiftUI often makes; move its thumb with `drag`.
- iPhone only (the Simulator says why): `two_finger_tap` on a selector or `element_type`
  (`{"type": "two_finger_tap", "element_type": "Map"}` zooms a map out; `taps`, default 1),
  `two_finger_drag` (two fingers side by side: `{"type": "two_finger_drag", "dy": -0.25,
  "element_type": "Map"}` tilts an Apple Maps map; `dy` is the travel as a fraction of the element's
  height, negative = up, `spread` the gap between the fingers in points (60), `duration` in
  seconds (0.6), `at` (0-1, default 0.5) how far down the element the travel is centred; the whole
  app when no selector is given. A sheet under the fingers drags instead of the map, so on a
  map with a sheet open at its middle height use `"at": 0.3`; built on private XCTest classes, so an
  Xcode that drops them refuses the action with the reason),
  `pinch` with `scale` (above 1 zooms in) and `rotate` with `radians` (two fingers; on the
  element a selector or `element_type` names — `Map`, `ScrollView`, `WebView`, `Image`, `Cell`,
  `Table`, …; an unknown name is refused — else the whole app; XCUITest starts a zoom-out with
  the fingers near the element's edges, so on a full-screen map under a sheet it drags the sheet
  instead), `orientation` with
  `value` `portrait`, `landscape_left`, `landscape_right` or `portrait_upside_down` (a flow turns
  the iPhone back to portrait when it ends; a `do` leaves it; apps that only run upright, such as
  Settings, do not turn), `set_picker` with the wheel's own text as `value` (`07`, not `7`) and
  its `index` (default 0). A value the wheel does not have ends XCTest's whole test: the FAIL
  line quotes XCTest's list of the wheel's values, and the next request starts a new runner.
- Simulator only: `shake` (the Simulator's Shake). XCUITest has no shake on an iPhone.
- `swipe`: gesture from `from` to `to` coordinates, or `direction`
  (`up`/`down`/`left`/`right`, the way the finger moves: `up` scrolls content down).
- `scroll_to`: swipe in `direction` (default `up`) until the selector is on screen,
  at most `max_swipes` (default 6) times; fails with the visible labels otherwise.
- `tap_first`: filter nodes, sort by frame keys, and tap the first match.
- `tap_nearest`: tap a target closest to one unambiguous anchor, e.g. the ⓘ of one
  Wi-Fi row: `{"type": "tap_nearest", "target": {"label": "More Info"},
  "anchor": {"label": "Office", "element_type": "StaticText"}}`. `axis` is `y`
  (same row, default) or `x` (same column).
- `screenshot`: save one named image. It first taps away any prompt declared in
  `setup.optional_permission_labels` that is on screen (one tree read, skipped when the flow
  declares none), so a prompt raised during a `pause` stays out of the image. Then it shoots
  until two shots 0.25 s apart differ by at most `stable_ratio` (default 0.005) of the screen
  below the status bar, for at most `stable_timeout` s (default 3), and keeps the last one: a
  popup still sliding or a toast still fading is never the image. A screen that never settled
  is named in the PASS line as `unsettled=<name>`: that image is not evidence. A ticking timer
  stays under the ratio; `"stable": false` takes one plain shot (a video or animation on purpose).
- `motion`: capture frames and assert a minimum changed-pixel ratio in a
  normalized `[left, top, right, bottom]` region.
- `dump`: write the on-screen nodes to `<name>-ui.json` (one flat JSON list: `label`,
  `type`, `id`, `value`, `frame`, tap `center`; a few tens of KB) and print the visible
  labels (screen order, status-bar digits removed) in the PASS line. Use it once to
  discover a selector; remove it from the final flow.
- `capture` (Simulator): `<name>.png` and `<name>-ui.json` of the same instant, the screenshot
  taken while the tree is read. End a comparison flow with it instead of `dump` + `screenshot`:
  a toast or an animation is then in both or in neither. Its picture is filed as evidence like a
  `screenshot` step's.
- `type_text`: type `text` into the focused field (US keyboard characters).
- `launch` / `terminate`: `simctl launch` / `terminate` the flow's app, or `"app":
  "<bundle id>"`; `launch` takes `launch_arguments`.
- `open_url`: `simctl openurl` with `url`. A custom-scheme link (`myapp://…`) goes straight to the
  app, with no prompt. An https link goes to the app only when the installed build's Associated
  Domains claim that domain; otherwise Safari opens the page, and a page that hands over to the
  app's scheme makes Safari ask "Open this page in “<App>”?" (`Cancel` / `Open`), so wait for that
  text and tap `Open`. Safari's
  page content is not in the accessibility tree: tap a link on the page with `tap_point`.

Any tap or swipe may carry `"settle": true` (or a number of seconds, default 2.5): after the
gesture the engine polls until two consecutive hierarchies match, then continues. It costs the
whole timeout on a screen that never stops animating, so it is opt-in per action;
`setup.settle_after_actions: true` turns it on for a whole flow.

Every `wait` timeout failure prints `visible labels: [Add Widget (StaticText), …]` for the
screen the flow stopped on, with each label's element type; when the wanted label exists under
another type it says so (`'X' exists as StaticText, not Button: add element_type or use
tap_first`), and otherwise lists the closest labels, so a wrong selector is fixed from the
FAIL line alone. `tap_label` without `element_type` taps the one node of any type carrying
the label when no Button does, and reports `fallback_type` in the results.

Visual capture uses Simulator's native framebuffer rather than AXe. Passing
flows capture nothing unless they contain `screenshot` or `motion`; passing
`motion` frames are deleted by default. Set `keep_frames: true` only when the
images themselves are needed. A failing run always keeps one screenshot and UI
hierarchy for diagnosis.

`post_delay` is capped at AXe's 10-second limit and the remainder is held by the
runner, so a longer settle time is expressed directly rather than by chaining
gestures. Prefer `pause` over a one-pixel `swipe` when a flow only needs to wait:
a swipe can scroll the screen it was meant to leave alone.

Selectors accept `label`, `label_contains`, `label_matches` (a regular expression searched in the
label; Simulator only), `label_is_empty`, `id` (the
accessibilityIdentifier, `AXUniqueId`), `value` (`AXValue`: "1"/"0" for a switch, the text of
a field), `element_type`, `enabled` (`false` matches a disabled button: "Continue stays disabled
until the form is valid"; a dump marks such nodes `"enabled": false`), and bounds nested under `frame`, such as `{"frame": {"min_y": 400,
"max_width": 200}}` (`min_`/`max_` of `x`, `y`, `width`, `height`). `id` is the most stable
key when the app sets identifiers; `tap_label` takes every key too. Missing or ambiguous
required selectors fail closed. Optional system prompts are declared under
`setup.optional_permission_labels`. The runner dismisses them from the same UI
hierarchy polling loop used by selectors (`wait`, the taps, `dump`, absence checks) and right
before a `screenshot`, so prompts that appear late do not need fixed sleeps or a separate
retry loop. `pause`, `tap_point` and `swipe` read no tree: a prompt raised during them stays
up until the next of those actions. Declare the prompt's label rather than tapping it by
coordinate; its position moves while it animates in.

A bare label is tapped on a system prompt, or on a Button outside any sheet only while a system
screen is up (StoreKit's sign-in alert); on the app's own screen (its tree's root carries the app's
name) a same-named button is the app's UI and is never tapped. One wait taps at most four prompts.

Bare labels answer in the order they are declared, so two prompts that share a button name
get the same answer: notifications and tracking both have `Allow`. A rule names the button
for one kind of prompt by a fragment of its title (case-insensitive), and is checked before
the bare labels:

```json
"optional_permission_labels": [
  {"title_contains": "Notifications", "tap": "Allow"},
  {"title_contains": "track", "tap": "Ask App Not to Track"},
  {"title_contains": "location", "tap": "Allow While Using App"},
  "Cancel"
]
```

A rule whose title matches owns that prompt: when its button is missing (another iOS
version, another language) nothing is tapped and the step times out showing the prompt's
labels, instead of a bare `Don’t Allow` answering it. Whichever button is tapped sets that
permission for the rest of the run (and what analytics records), so declare the answer the
test needs. A prompt that is itself under test gets its own step, not an entry here.

System sheets that block a Simulator flow and their dismiss labels: notification
permission (`Allow` / `Don’t Allow`), App Tracking Transparency (`Ask App Not to Track` /
`Allow` on iOS 26, `Allow Tracking` before), location (`Allow While Using App` / `Don’t
Allow`), StoreKit sandbox sign-in "You must enter both your
Apple Account and password." (`Cancel`). Declare all of them in
`setup.optional_permission_labels` for any flow that reaches a paywall or
StoreKit call; the sheet persists across fresh installs. A flow that taps a link in Safari is the
exception: `Cancel` also dismisses its "Open in “<App>”?" prompt and the link is lost, so declare
`Open` there instead.

The App Store review sheet ("Enjoying <App>? … Not Now", from `requestReview`; a debug build
shows it every time it is asked for) swallows the next tap while it is up. On the iPhone it sits
in the app's own tree, not in an alert, so only a rule answers it: declare
`{"title_contains": "Enjoying", "tap": "Not Now"}` and every wait, tap and `expect` closes it
when it comes, whenever it comes. A bare `Not Now` never does: the app's own screens use that
label too. On the Simulator it is not in the accessibility tree at all: find `Not Now` on a
`screenshot` and close it with `tap_point` before the next tap.

`tap_nearest` may declare a `success` selector and one or more `dismiss`
selectors. If a declared modal appears instead of success, the runner dismisses
it, resolves the original anchor/target again, retries once, and requires the
success selector. This keeps paywalls and other gates in flow data rather than
feature-specific Python.

Scalar preferences support booleans, numbers, and strings. For a Codable value
stored as JSON `Data` in UserDefaults, use `{"$json_data": {...}}`; the runner
encodes that object as UTF-8 data before launch. Keep model-specific fixtures in
the flow file, never in the engine.

Matrix variants: `setup.appearance` (`light`/`dark`) and `setup.content_size`
(a `simctl ui content_size` name), or `--appearance` / `--content-size` on the
command line, which win over the flow. The runner applies them with `simctl ui`
before launch, restores the simulator's previous values after the run (pass, fail or
interrupted; see "One run per simulator"), and names the task `<flow>@dark@xxl` so each variant is its own report
row. An app that forces its own theme from stored settings needs that setting
seeded in `preferences` as well.

The clip starts where the evidence does: the relaunch at a flow's head is cut, so it
begins once the setup launch and any leading `launch` / `activate` / `terminate` steps are
done (minus 0.3 s). Mark a later step `"clip_start": true` to start just before it (the first
tap that matters, past a splash or loading screen); `"setup": {"clip": "full"}` keeps the whole
recording, for a flow whose evidence is the launch itself. `metrics.json` names the cut in
`video_from_seconds`.

With `--record`, every step also stores the visible labels in `metrics.json`
(`step_labels`, with the second it ended in the video); `fastUIReview` prints
them per SHEET and copies them into the review notes.

Prebuilt app: `"app": {"bundle_id": "…", "prebuilt": true, "simulator": "<UDID>",
"project_root": "<dir>"}` drives whatever is installed on the simulator (a system app such as
`com.apple.Preferences`, a build Xcode installed) without `project`, `derived_data` or
`app_path`. `fresh_install` then defaults to false; set it true only together with an
`app_path` to reinstall. Start such a flow with `{"type": "launch"}`.

If an `axe` call fails with a SimulatorKit/PrivateFrameworks error, AXe is older
than 1.8.0 and the selected Xcode is 27: `install.sh` unpacks the bundled 1.8.0 from
`vendor/`. On Xcode 27 AXe also needs Device Hub running; the engine opens it when it is not.
Pillow is only needed by `motion`, `fastUIReview` and `fastEvidenceSheet`.

For a new task, generate the smallest temporary flow containing only its
state/actions/assertions, then remove it after the run. Save reusable flows only
when the user requests persistence. The engine itself should never be changed
for a new screen.

## One run per simulator, and nothing left behind

A flow run holds a lock on its simulator (`~/Library/Caches/fast-ui/locks/<udid>.lock`) from the
build to the end. A second run on the same simulator prints `BUSY task=<flow> error=simulator
busy: <udid> is running <flow> (pid …)` and exits 3 before touching anything; `fastSimulatorTest
do` on that simulator fails the same way. `FAST_UI_LOCK_WAIT=<seconds>` waits for the lock instead.
`--build-only` takes no lock.

The lock file is also a journal of what the run changed: the appearance and text size it set,
the preference keys it seeded, the app it launched. When the run ends (PASS, FAIL, Ctrl-C,
SIGTERM or SIGHUP) the engine restores the appearance and text size, terminates the app (the next
run, or a person, would otherwise start on whatever screen the flow ended) and deletes the
seeded keys; on a kept install (`fresh_install: false`) a key that already held a value gets that
value back. `--keep-state` keeps the app running and the keys. An interrupted run prints
`INTERRUPTED task=… step=… error=interrupted by SIGTERM` and exits 130. A run killed with SIGKILL
cannot clean up: the next run on that simulator repairs from the journal first and says so with
`WARN dirty=1: previous run pid … was killed before teardown; repaired ui, bundle_id, preferences`.

A flow with `"fresh_install": false` relaunches the app (`simctl launch
--terminate-running-process`), so it starts from the app's first screen; `"relaunch": false` in
`setup` brings a running app to the front as before.

`"location": "37.6547,-122.4077"` in `setup` (or `FAST_UI_LOCATION` in the environment, which
ui-gate sets from its manifest) grants the app location and puts the Simulator there after the
install and before launch: an uninstall drops the app's grant, so a grant made before the run is
gone by launch and the app asks again. `fastDeviceTest` ignores it (an iPhone keeps its own place).

## Host steps and variables (Simulator)

A flow can run a command on the Mac between screen steps: another phone's server calls (a second
user joining the room this phone hosts), the Mac's Wi-Fi off for an offline state. Its JSON
output fills `${name}` in later steps.

```json
{"version": 1, "name": "room-join", "cwd": "../tools", "vars": {"guest": "Sam"},
 "actions": [
  {"type": "wait", "label_matches": "^[A-Z0-9]{6}$", "save": {"var": "code"}},
  {"type": "host", "run": ["python3", "peer.py", "join", "${code}", "--name", "${guest}"],
   "save": {"member": "member.id"}, "timeout": 30, "undo": ["python3", "peer.py", "leave", "${code}", "${member}"]},
  {"type": "wait", "label": "1 request"},
  {"type": "undo", "run": ["python3", "peer.py", "close", "${code}"]}
 ]}
```

- `host`: `run` is an argv list (no shell), started in the flow's `cwd` (relative to the flow
  file; default the flow's folder) with the Mac's environment. A non-zero exit, a timeout
  (`timeout`, default 30 s) or a missing `save` field fails the step with its reason. `save`
  maps a variable to a dotted path in the command's JSON stdout (`data.members.0.id`; a value
  that is not a string is kept as JSON). The run's `metrics.json` keeps each host step's first
  500 characters of stdout and the names it saved.
- `vars` sets starting values. Built-ins: `${udid}`, `${bundle_id}`, `${flow_dir}` (the resolved
  `cwd`). An unknown `${name}` fails its step before it runs; a value is filled in once (a value
  holding `${…}` stays as it is).
- `wait` with `"save": {"var": "code"}` keeps the label (or, with no label, the value) of the
  first match, top-left first: read a code the app shows, then pass it to a host step.
- `undo` on a host step is filled in after that step saved (a name it uses that neither the
  variables nor the step's `save` give fails the step before its command runs), and runs when the flow ends (PASS,
  FAIL or Ctrl-C), last declared first, before the app is terminated. A failing undo prints
  `WARN undo …` and does not fail the run. Each declared undo is written to the simulator's
  journal, so a run killed with SIGKILL has it run by the next run's repair
  (`repaired …, undo`), or by the next `fastSimulatorTest do` on that simulator. An `undo` action runs its command now; its failure fails the step.
- An undo that brings the network back runs before the undos declared ahead of it (a cleanup
  that calls the server), so it waits until the server answers again
  (`["/bin/sh", "-c", "networksetup -setairportpower en1 on; for i in $(seq 40); do curl -s -o /dev/null -m 3 https://<server> && exit 0; sleep 1; done; exit 1"]`).
- Wi-Fi off is not offline when the Mac has another way out: an iPhone on USB (tethering, an
  `en` port of its own) or Ethernet keeps the app online. Follow the Wi-Fi-off step with a host
  step that fails while the server still answers, so the run fails instead of capturing an
  online screen as the offline state.
- `fastSimulatorTest do` runs host steps too and takes `--vars '<json object>'`; its line ends
  with ` vars={…}` (pass it to the next request's `--vars`) and ` undo_pending=[[…]]`: a `do`
  runs no undo, so send each one later as `{"type":"undo","run":[…]}`.
- Never call `fastSimulatorTest do` (or another flow) from a host step: the flow holds the
  simulator and the request gets `BUSY`.
- Simulator only: `fastDeviceTest` refuses a flow or request with `host`, `undo` or `save`
  (`step N: host steps run on the simulator only (fastSimulatorTest)`), since an iPhone run is
  one XCUITest request with no Mac step in the middle; also one with a `${…}` (its runner would
  type the name) or a `label_matches` (its runner ignores the key, so the wait would pass at once).

## SwiftLint and build failures

Test builds skip SwiftLint: the build runs with a no-op `swiftlint` first on `PATH` and as an
exported shell function (which also beats a phase that puts `/opt/homebrew/bin` ahead of `PATH`
in sh/bash). The run prints `lint=shimmed (<phase>)` on stderr when the project has a SwiftLint
phase, or `lint=not-shimmable (<reason>)` for a phase the shim cannot reach (swiftlint called by
path, through `mint`, a PATH prepend in zsh, or the SwiftLint build-tool plugin). `"skip_lint":
false` in `app`, or `FAST_UI_SKIP_LINT=0`, lints (`lint=on`). `fastDeviceTest`'s build of an
app's own tests skips it the same way.

A failed build says why: `build failed in <command or run-script phase> first error: <file:line:
error: …> (+N more) log=<derived_data>/.fastui-build.log`, with a hint when SwiftLint failed it.

## Physical iPhone (`fastDeviceTest`)

The same flow JSON runs on a device. Unused keys (`simulator`, `derived_data`,
`app_path`, `fresh_install`) are ignored; `app.device` or `--device` picks the
iPhone (required when several are connected).

```bash
fastDeviceTest flow.json --device "My iPhone"          # one-shot, ~14 s
fastDeviceTest serve --device "My iPhone"              # keep a runner alive, ~5 s
fastDeviceTest flow.json --device "My iPhone"          # via the runner, ~5 s
fastDeviceTest do '{"type":"tap_label","label":"Continue"}' --device <d>   # ~1 s
fastDeviceTest do '{"type":"screenshot","name":"now"}' --device <d> --out <dir>
fastDeviceTest stop --device <d>
fastDeviceTest lock --device <d>                       # end of the work: stop + lock the screen
fastDeviceTest build --project /abs/MyApp/MyApp.xcodeproj --scheme MyApp-DEV \
  --configuration Debug-DEV --bundle-id com.example.app --install --device <d>
```

- `build` builds the app for any iPhone (`generic/platform=iOS`, so a runner on the iPhone is not
  disturbed) into the Simulator flows' `derived_data` (default `build/fast-ui-dd` beside the
  project), under their build lock: the `-iphoneos` products sit beside the `-iphonesimulator`
  ones and the packages are kept once, so a project needs one folder, not one per platform.
  SwiftLint is skipped as in a Simulator build. It prints `BUILT app=<link>`; `--install` then
  installs it on `--device` (`INSTALLED device=<name>`). Several built apps are an error that names
  them: pass `--configuration` and `--bundle-id`. A failed build reads like the Simulator's, with
  `log=<derived_data>/.fastdevice-build.log`.

- The runner (`device-runner/`, its `.xcodeproj` committed; regenerate with `xcodegen
  generate` after editing `project.yml`) is cached per Xcode + signing profile + runner
  source in `~/Library/Caches/fast-device-test`; `--rebuild-runner` forces a rebuild. A build
  unused for 14 days is deleted (`FAST_DEVICE_RUNNER_KEEP_DAYS`), so a phone idle that long
  waits 1–2 min for its runner once.
- `--device` takes a UDID, the full name, or a unique part of the name.
- `do` skips XCUITest's wait-for-idle by default (`--idle-wait` keeps it); a flow skips it with
  `setup.wait_for_idle: false`. The runner then waits for the layout itself; the report shows
  `wait_for_idle`.
- Taps (`tap_label`, `tap_point`, `tap_first`, …) go straight to XCTest's event synthesizer, as
  WebDriverAgent does, held 0.08 s: about 0.25 s sooner than `XCUICoordinate.tap()` on taps the
  screen answers quickly (checked on iOS 18.5, and on iOS 27.2.1 Liquid Glass tab bars and back
  buttons); a tap that opens a screen gains nothing, the transition is the wait.
  `setup.touch: "xcuitest"` (or `"touch": "xcuitest"` in a request) taps through XCUITest again; a
  sideways iPhone or an Xcode without the private event record does by itself.
- Signing: an existing development profile that lists the device and matches a
  non-revoked keychain identity; never the bundle id of an installed app unless
  `FAST_DEVICE_PROFILE=<uuid>` pins one (that replaces the app: ask the user first).
- `setup.preferences` → launch arguments (one launch, never persisted);
  `setup.content_size` → `-UIPreferredContentSizeCategoryName`; `setup.appearance`
  → `XCUIDevice.appearance`, restored after the flow.
- Artifacts: `~/Library/Caches/fast-ios-device-test/artifacts/<project>-<hash>/fast-device/<task>/<run>/` (`FAST_DEVICE_ROOT`).
- `--record` (one-shot runs) keeps XCTest's own screen recording of the iPhone and
  re-encodes it at the same review quality as the Simulator: a PASS keeps
  `<artifacts-root>/<task>/final[-<session>].mp4`, a FAIL `run.mp4` in its run folder.
  Without `--record` no clip is kept, a failing flow included: the runner reports a FAIL
  in its result file, so for XCTest the test passed and its recording is deleted.
  The full-resolution original stays inside `result.xcresult`. Details in
  [device.md](device.md).
- `--session <name>` (or `FAST_UI_SESSION`, shared with the Simulator engine) tags
  `metrics.json`, so `fastUIReport` and `fastUIReview` collate device runs too (the
  column is the iPhone's UDID prefix).

## Reviewing recordings

`scripts/fast_ui_review.py --root <artifacts-root> --session <name> [--interval 1.0]
[--change-threshold 0.01] [--columns 6] [--out <dir>]` (launcher `fastUIReview`)
reads every `metrics.json` of the session that has a video (Simulator or iPhone runs) and writes
`<out>/<task>-<sim>.png`: a header with the case name, status and the flow's
`expect` text, then one frame at the end of each flow step (labelled with the
step name) plus one every `--interval` seconds. Interval frames whose pixels
changed less than `--change-threshold` (share, 0–1) against the previous kept
frame are dropped; step frames are always kept. Each `SHEET` line reports
`frames=kept/total` and `tokens≈` (pixels / 750, Claude's image cost).

It also writes `<out>/review-notes-<session>.json`:

```json
{"a01-native": {"simulator": "452BF01E", "status": "pass", "expect": "...",
                "sheet": "...png", "video": "...mp4", "verdict": null, "note": ""}}
```

The reviewer fills `verdict` (`OK` / `product bug` / `flow bug`) and `note`;
running the tool again keeps them. The `NOTES ... pending=N` line counts cases
without a verdict.

`--combined <video.mp4> --manifest <items.json> [--title-seconds 2.5] [--tolerance 0.5]`
verifies a concatenated deliverable instead: the manifest is the list of
`{path, title, subtitle}` the file was built from (one title card per clip). The
tool reads every clip's duration, samples the middle of each title card and the
last second of each clip into `combined-titles.png` / `combined-ends.png`, writes
`combined-timeline.json`, and prints `COMBINED items=N expected=…s actual=…s
delta=…s OK|MISMATCH` (exit 2 on mismatch).

Frames come from AVFoundation through a Swift helper, so no ffmpeg is needed. The
sheets are meant to be read one by one; the PASS line only proves the selectors
resolved. Device runs carry no per-step times, so their sheets use the interval grid
only.

## Evidence folder (filed after every flow run)

A flow run on either engine is filed as PR evidence when it passed, or when it is a
**before** run (`--before`, or `"evidence": {"role": "before"}`) that failed at or after its
outcome step. Nothing else is filed: `do`, `--build-only`, other failures.

```
~/Desktop/<project> <ticket>/          FAST_EVIDENCE_DIR overrides ~/Desktop
  evidence/                            what the PR attaches, and only that: attach it whole
    <ticket>.jpg                       captioned sheet
    <case>.mp4, <case>-before.mp4      the run's clip (--record), already 960 px
  source/sheet.json                    fastEvidenceSheet spec: edit, then render again
  source/shots/<case>/<role>-<shot>.jpg   720 px, JPEG 80, ~50–150 KB
  source/runs.json                     per case: the code it was filed from, when, its flow
```

- **Ticket**: the flow's `evidence.ticket`, else `FAST_EVIDENCE_TICKET`, else the upper-case
  keys in the git branch of `project_root` (`feature/PRJ-12_PRJ-13-x` → `PRJ-12 PRJ-13`), else
  the branch name. A `project_root` outside git with no ticket given files nothing.
- **Project**: `evidence.project`, else `FAST_EVIDENCE_PROJECT`, else the main checkout's folder
  name, so a `git worktree` of the base branch files into the ticket's folder. A plain copy
  (`cp`, `git archive`) of the base branch needs `FAST_EVIDENCE_TICKET` and
  `FAST_EVIDENCE_PROJECT`.
- **Outcome step**: the action with `"outcome": true`, else the last action that is not a
  `screenshot`, `dump`, `motion` or `pause`. A before run is usually the after flow on the base
  build: it fails at the `wait` for the fixed state, and that screen is the bug. A failure
  earlier (launch, a tap on the way) is a broken flow and is not filed. A before FAIL files the
  flow's screenshots it reached plus `failure.png`.
- **Case**: `evidence.case`, else `<task>-<device>`, so a matrix files one case per variant and
  device. A re-run of a case replaces its images and clip and keeps the cell's text and place in
  the sheet; a cell deleted from `cells` and listed in `"removed"` is not added back.
- **Text**: `evidence.label` (default `<task> · <device>`, `· before` added for before cells),
  `evidence.caption` (default: the flow's `expect`), `evidence.before_caption`.
  `evidence.shots` picks and orders the shots; `evidence.sheet` names another sheet
  (`evidence/<sheet>.jpg`, spec `source/sheet-<sheet>.json`).

```json
"evidence": {"label": "G2 · Off", "caption": "reopen: false → no paywall",
             "before_caption": "paywall on every reopen", "shots": ["main"]}
```

- The PASS/FAIL line ends with `evidence=file://…` when the run was filed, or
  `evidence_error=…` when filing failed; the run's own result never changes. A failing run of
  a case that already has filed evidence ends with `evidence_stale=<case> kept_from=<time>`:
  the old pictures stay, but the case is marked until a passing run files it again.
- **Stale cases**: each filed case records a fingerprint of the code it ran (the content of
  `app.build_inputs`, worktree edits and untracked files included; a commit of the same content
  keeps it). `fastEvidenceSheet --stale <evidence folder | project_root>` prints one
  `FRESH`/`STALE` line per case (reason: code changed, last run failed, or filed before 1.21.0)
  with the `rerun=` command, and exits 1 when any case is stale. Run it before the PR and retake
  only those; never rerun every flow for the sheet.
- **Dropping a case** (a wrong test, an obsolete case): `fastEvidenceSheet --drop <case> …
  --folder <project_root>` (or the evidence folder as the argument) deletes its shots, clips,
  cells and record and builds the sheets again. A later passing run files it afresh; `"removed"`
  is for a cell that must never come back.
- A filed PASS run in the default root (`fast-ui`, `fast-device` under the artifacts home) keeps only
  `metrics.json`, its `video` pointing at the filed clip, so `fastUIReport`, `fastUIReview` and
  `fastEvidenceSheet` `task` cells still work. A root set with `--artifacts-root`,
  `FAST_UI_ROOT` or `FAST_DEVICE_ROOT` is copied from, never emptied.
- `FAST_EVIDENCE=0` or `"evidence": false` in the flow files nothing (throwaway runs).
- **Flows**: keep a ticket's flows in `source/flows/` of its folder.
  `fastEvidenceSheet --folder <project_root>` prints `FOLDER path=… flows=…` and creates that
  folder; outside git it fails and says to set `FAST_EVIDENCE_TICKET`. A flow there is outside
  the repo, so it names `app.project_root` (and `derived_data`, `app_path`) as absolute paths.
- The folder is the user's to attach and delete after the merge; the tool never uploads.
  Anything else the PR shows (a dashboard screenshot, a Jira picture) goes into `evidence/` too,
  so the user attaches one folder and misses nothing. Folders filed before 1.19.0 keep the files
  at the top level.

## Evidence sheet for a PR (`fastEvidenceSheet`)

`scripts/fast_evidence_sheet.py <spec.json>` (launcher `fastEvidenceSheet`) lays chosen
screenshots side by side with a title, a label and a caption per cell, for a PR or a
ticket. It is not a review tool: `fastUIReview` samples a recording, this one shows the
outcome of each case.

```json
{
  "title": "PRJ-12 · Paywall gating (Staging, iPhone iOS 26.6)",
  "root": "/abs/MyApp/build/evidence-prj-12/device",
  "out": "/abs/MyApp/build/evidence-prj-12/pr/gating.jpg",
  "cells": [
    {"task": "gating-prod", "shot": "1-paywall", "label": "G1 · Production", "caption": "paywall on reopen"},
    {"task": "gating-off", "shot": "main", "label": "G2 · Off", "caption": "reopen: false →\nno paywall"},
    {"image": "/abs/before.png", "label": "Before", "caption": "the bug"}
  ]
}
```

- `root` is the `--artifacts-root` the flows ran with. A `task` cell takes `<shot>.png`
  from that task's newest **passing** run (`metrics.json` status `pass`; Finder files
  and failing runs are skipped); `"run": "<run folder>"` pins one, e.g. a "before" shot
  from a failing run. An `image` cell takes any file. Relative paths resolve against the
  spec file. A filed PASS run keeps only `metrics.json`; its `task` cells take the filed shot.
- Captions wrap to the cell (`\n` forces a break); the font covers Vietnamese and other
  diacritics. Cells are 360 px wide (`cell_width`).
- Reviewers read the sheet on a landscape desktop screen, so without `columns` it comes out
  landscape, about 16:10: phone shots are ~2.6× taller than wide, so 7 cells take one row,
  15 take two rows of 8, 30 take three of 10. Set `columns` only for a reason (a before/after
  pair per row); order the cells so each group starts a row where it can.
- `out` ending in `.jpg` (the default) writes JPEG quality 80: seven phone shots are
  ~300 KB and still readable at 2× zoom. `.png` keeps it lossless (~3× larger).
- Every cell is checked first; one FAIL line lists every missing shot together with the
  shots that run does have. Success prints `SHEET cells=… columns=… size=WxH kb=… tokens≈… path=file://…`.
  Read the sheet back before handing it over.

## Matrix: appearance and Dynamic Type

Both engines take `setup.appearance` / `setup.content_size` or the CLI overrides
`--appearance light|dark` and `--content-size <simctl name>`, and suffix the task
(`flow@dark@xxl`) so `fastUIReport` shows each variant as its own row. The
Simulator engine sets `simctl ui` and restores the previous values afterwards;
the device runner sets `XCUIDevice.appearance` (restored after the flow) and
passes the size as `-UIPreferredContentSizeCategoryName`, which lasts one launch.
An app that pins its own theme (e.g. an `appThemeMode` setting) or uses fixed point
sizes ignores these; seed the theme via preferences, and treat text that does
not grow at `accessibility-*` sizes as a product finding.

## Step-by-step requests (`do`)

`fastSimulatorTest do '<action or array>' [--simulator <udid>] [--app <bundle id>] [--out <dir>]
[--prompt-labels <labels>]` runs actions on what the Simulator shows now (no build, install,
launch or preferences) and prints `PASS <type>|actions=N [screenshot=…] [ui=…] labels=[…]` or
`FAIL … step=K type=… error=… labels=[…]`; `fastDeviceTest do` prints the same on the iPhone. Pictures and dumps go to `--out` (default `~/Library/Caches/fast-ui/do`), never the shell's folder.

- An array stops at its first failure. `expect` (a selector object) and `expect_timeout`
  (default 2 s) on any action wait for the screen the step leads to, so a wrong guess stops
  there; an `optional` tap that found nothing skips its `expect`.
- In an array, a gesture whose label, `label_contains` or `id` reads like Delete, Remove, Erase,
  Reset, Pay, Buy, Purchase, Subscribe, Send, Sign Out, Log Out, Unpair, Forget, Xóa, Gỡ, Đăng
  xuất, Thanh toán, Mua, Gửi or Đặt lại (`deleteAccountButton` and `btn_delete` count) refuses the
  whole request before anything runs, unless it carries `"confirm": true`. It is a word list,
  not an understanding of the app: add words with `FAST_GUARD_WORDS="archive, block"`;
  `tap_point`, `drag` and `swipe` are never checked; one-action requests and flows are not checked.
- A request that is not JSON, not objects, or has a non-object `expect` is refused the same way,
  on stderr. If every step ran but the closing tree read failed, the line says
  `PASS … read=failed (…)`: do not send the steps again.
- `FAST_SIMULATOR` / `FAST_UI_APP` are the defaults for `--simulator` / `--app`, `FAST_DEVICE` for
  `--device` on every `fastDeviceTest` command. `--app` also names the bundle id the screen map
  records the steps under.

## Home Screen widgets (Simulator)

Measured on iOS 27.0, iPhone 17 Pro (2026-11-23), with `do --app com.apple.springboard`; the
coordinates are points on that 402 × 874 screen.

- Edit mode: `long_press` 1.5 s on an empty part of the page; on a page full of widgets, the empty
  part of the Dock (`x` 60, `y` 805). The status bar does not start it.
- Gallery: `tap_label` `Edit` (`expect` `Add Widget`), `tap_label` `Add Widget`, `tap_label`
  `Search Widgets` (`optional`), `type_text` the app's name, then `tap_point` the result row
  (135, 255): its label is also the app icon's on the page behind.
- The picker's blue button is labelled ` Add Widget`, with a leading space: `{"type":
  "tap_label", "label_contains": "Add Widget", "element_type": "Button"}`.
- The app's next widget: `{"type": "drag", "from": [330, 500], "to": [40, 500], "hold": 0,
  "duration": 0.25}`, then `wait` for its display name. A `swipe`, or a drag that rests first,
  picks the preview up instead of turning the page.
- Appearance: `Edit` → `Customize`, then `tap_label` `Default`, `Dark`, `Clear` or `Tinted`; close
  the panel with a `tap_point` above it (200, 60). Leave edit mode with `tap_label` `Done`
  (`optional`).
- Add one widget per request and read its PASS line before the next one: a wrong selector inside
  a shell loop fails once per widget.

## Screen map (`fastUIMap`)

Every `fastSimulatorTest` flow and every `fastDeviceTest` flow or `do` adds what it read anyway
to a map of the app: which screens it saw, the selectable nodes on each (label, id, element
type per engine), and which step led from one screen to the next. Nothing extra is read or
tapped. The map lives in `~/Library/Caches/fast-ui-map/<bundle id>.json`, one per app, shared
by Simulator and iPhone runs.

```bash
fastUIMap                                    # every app with a map, size and file
fastUIMap com.apple.Preferences              # one line per screen and the steps from launch
fastUIMap com.apple.Preferences --find about # selector, types and steps for a label or id
fastUIMap com.apple.Preferences --screen s4  # every node of one screen
fastUIMap com.apple.Preferences --path-to about  # a guarded request to that screen, for `do`
fastUIMap clear com.apple.Preferences        # or: fastUIMap clear --all
```

- `--path-to <text>` prints `PATH … steps=N [select=…]` and one JSON array: the recorded steps
  from an entry screen (launch the app first) to the screen titled with the text (else the one
  showing it), each with an `expect` that only the next screen shows. Paste it into `do`: one
  request, one stop at the first surprise.
- A screen is known by its navigation title and its controls; scrolling stays on one screen.
- Only steps that succeeded become paths; a selector that timed out never does. A step with no
  tree read before it (a `tap_point` right after a `swipe`) starts from an unknown screen.
- A flow's last step has no destination unless an action after it read the tree; a `do` always
  ends with a read.
- Screens not seen for 60 days are dropped, at most 400 per app. A map is a hint from earlier
  runs: the flow still verifies, and deleting the folder is always safe.
- Labels can include user data (names, emails). Long text is not kept, but never copy a map
  into a repo, PR or ticket.
- `FAST_UI_MAP=0` turns recording off; a map that cannot be saved prints
  `map=not-saved (<reason>)` and never changes PASS/FAIL.

## Environment variables

- `FAST_UI_ROOT`: artifacts root for `fastSimulatorTest` (runs, screenshots, videos).
- `FAST_UI_SESSION`: default `--session` for both engines.
- `FAST_VIDEO_LONG_SIDE` / `FAST_VIDEO_KBPS`: review-quality re-encode of recordings
  (960 / 800); `FAST_VIDEO_LONG_SIDE=0` keeps the original clip.
- `FAST_UI_KEEP_DAYS`: prune age for run artifacts (3 days) and for the default `do` folder
  `~/Library/Caches/fast-ui/do` (a folder given with `--out` is never pruned); `0` disables pruning.
- `FAST_DEVICE_RUNNER_KEEP_DAYS`: an iPhone runner build unused this long (14 days) is deleted
  when a runner starts; never the one starting nor one a process runs from; `0` keeps them all.
- `FAST_UI_BUILD_KEEP_DAYS`: a project's `derived_data` no flow used this long (14 days) is deleted
  when a flow or `fastDeviceTest build` uses another one; only a folder a flow built in that holds
  nothing but a build, never one a build is running in; `0` keeps them all.
- `FAST_ARTIFACTS_HOME`: parent of every project's default artifacts
  (`~/Library/Caches/fast-ios-device-test/artifacts`). `FAST_ARTIFACTS_MAX_MB`: size cap of that
  home, oldest runs go first (2048; `0` disables). `FAST_ARTIFACTS_PROTECT_MIN`: runs written to
  within this many minutes are never deleted (30). The `fastUnitTest` build cache lives in
  `FAST_UNIT_TESTS_HOME` (`~/Library/Caches/fast-ios-device-test/unit-tests`); caches unused for
  `FAST_UNIT_CACHE_DAYS` (30; `0` keeps them) are deleted by the next `fastUnitTest`; `clean --list`
  shows them and `clean --builds` deletes them by hand.
- `FAST_DEVICE_ROOT`: artifacts root for `fastDeviceTest`.
- `FAST_EVIDENCE`: `0` files no evidence. `FAST_EVIDENCE_DIR`: where evidence folders go
  (`~/Desktop`). `FAST_EVIDENCE_TICKET` / `FAST_EVIDENCE_PROJECT`: name the folder when the
  branch or checkout cannot (a copy of the base branch).
- `FAST_DEVICE_PROFILE`: provisioning profile UUID or path for the device runner.
- `FAST_DEVICE_DEVELOPER_DIR`: Xcode to build/run the device runner with.
- `FAST_DEVICE_PORT` / `FAST_DEVICE_IDLE`: runner port (8765) and idle timeout in seconds (300).
- `FAST_GUARD_WORDS` / `FAST_GUARD_SINGLE=1`: more destructive words; check one-action `do`
  requests too (the `ui-explorer` subagent sets it).
- `FAST_DEVICE_CACHE`: runner cache root.
- `FAST_DEVICE` / `FAST_SIMULATOR` / `FAST_UI_APP`: defaults for `--device`, `--simulator` and
  `--app` (step-by-step `do`).
- `FAST_UI_MAP=0`: no screen map recording; `FAST_UI_MAP_DIR`: map folder
  (`~/Library/Caches/fast-ui-map`).
- `FAST_UI_LOCK_WAIT`: seconds a flow waits for a busy simulator (0: fail at once with `BUSY`);
  `FAST_UI_LOCK_DIR`: lock and journal folder (`~/Library/Caches/fast-ui/locks`).
- `FAST_UI_ONE_SIMULATOR=1`: before booting a simulator, shut down the other iPhone and iPad
  simulators nobody uses (a line on stderr names each). Spared: one with an app open or tests
  running, held by a flow, booted under 40 s ago, or paired with a watch simulator that is on.
  An open system app (Settings, Safari) does not count as use.
- `FAST_UI_SKIP_LINT=0`: lint in test builds (default: SwiftLint skipped).

## Cache model

The engine also stores its app-build fingerprint inside the configured
DerivedData directory. It never compares source timestamps with the `.app`
directory timestamp, because incremental Xcode builds can preserve an older
output timestamp and otherwise trigger the same build forever. If inputs change
during a build, no new fingerprint is committed and the next invocation safely
rebuilds once more.

## Troubleshooting

- Several iPhones connected → pass `--device` (name or UDID); the launcher never guesses.
- `is busy: another runner holds it` → another agent is serving that iPhone; use a
  different one. Never `stop` a runner you did not start.
- `no usable development profile` → sign in to Xcode once (Settings › Accounts)
  and run any app on that iPhone, or set `FAST_DEVICE_PROFILE`. When it says each profile
  would install over a real app, use another iPhone, or ask the user before setting it.
- `Unable to Install … identity no longer valid` → a revoked certificate; rerun
  with `--rebuild-runner` after removing it from the keychain.
- The device must be unlocked, in Developer Mode, trusting this Mac, with
  Settings › Developer › Enable UI Automation on if iOS asks.
- A tap reports PASS but nothing changed → check `labels` in the output; only
  on-screen elements match, so the target may need a `swipe` first.
