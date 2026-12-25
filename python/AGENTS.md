# doc-teleprompter-python: documentation repository (split layout)

The original single repository (teleprompter, Python/GTK4) was split into three independent sibling repositories
without history. Old path -> new location:

- teleprompter.py, samples/, tools/build_pyz.py, packaging/arch/PKGBUILD -> src-teleprompter-python/ (same relative paths)
- README.md, skills.md, docs/ (ROADMAP, requirements, LaTeX manual), AGENTS.md -> doc-teleprompter-python/ (this repo, same relative paths)
- tests/test_teleprompter.py -> test-teleprompter-python/tests/ ; script.txt (legacy untimed example) -> test-teleprompter-python/data/script.txt
- git_wrapper (binary) is not distributed.
Commands in the text below that say `python3 -m unittest discover -s tests`, `tools/build_pyz.py` or `python3 teleprompter.py`
refer to the original single-tree layout: run the tests from test-teleprompter-python (cmake -S test-teleprompter-python -B build && ctest --test-dir build)
and the program from src-teleprompter-python.

---

# AGENTS.md — Teleprompter

Guidance for AI agents working in this repository.

## Project

A single-user, local Linux **teleprompter**: shows a fullscreen scrolling script while
recording the presenter with the webcam and microphone via `ffmpeg`. The recording is
**clean** — the script text is never composited into the video. Target machine: an
Arch Linux laptop with a Wayland session, 1920x1200 display, integrated camera.

## Hard rules

- **Python 3 + GTK4 via PyGObject only.** No Tkinter, no Qt, no browser/webview.
- **No npm, no pip packages.** Only the Python standard library, PyGObject, and the
  system `ffmpeg`/`ffprobe` binaries. Do not add dependencies.
- Keep the whole app in **one file**: `teleprompter.py`. `samples/test-script.txt` is
  data shipped with the build, not application code.
- Recording happens **exclusively by spawning `ffmpeg` as a subprocess**. Do not use
  OpenCV, GStreamer bindings, or any in-process encoder.
- **The script text must never end up in the recording.** ffmpeg captures the camera
  device directly; the on-screen UI is not part of the recorded stream.
- **No camera preview in the UI** (deliberate product decision). The camera opens only
  while recording; when idle the webcam LED and power stay off.
- Keep it simple. Small functions, stdlib only. No user-facing config files, no plugins,
  no frameworks. The one exception is the disposable recent-script cache at
  `$XDG_STATE_HOME/teleprompter/recents.json`; it must stay best-effort and its loss
  must never prevent a script from opening.
- This is the Codeberg `minervarr/teleprompter` checkout. Commit and push with
  `./git_wrapper`; never rewrite published history.

## Environment (verified on this machine)

- Arch Linux, Wayland session (`wayland-1`)
- Python 3.14.7, PyGObject 3.58, GTK 4.24 (install dependency: `sudo pacman -S python-gobject`)
- `ffmpeg` 9.0.2 with libx264 + AAC; `ffplay`/`ffprobe` present
- Camera: `/dev/video0` (Integrated Camera, MJPG up to 1920x1080@30). Default capture: **1280x720@30**
- Audio: PipeWire (PulseAudio-compatible). Capture device: `-f pulse -i default`

### Verified recording command (do not change casually)

```sh
ffmpeg -hide_banner -loglevel error -nostats \
  -f v4l2 -input_format mjpeg -video_size 1280x720 -framerate 30 -i /dev/video0 \
  -f pulse -i default \
  -c:v libx264 -preset veryfast -crf 23 -pix_fmt yuv420p \
  -c:a aac -b:a 160k \
  -movflags +faststart -y OUT.mp4
```

Stop recording by writing `q` to ffmpeg's **stdin** (finalizes the file incl. faststart).
Never SIGKILL; `terminate()`/`kill()` only as a last-resort fallback after `q` times out.

## Files

The app stays one file at the repository root; everything around it is grouped.

```
teleprompter.py     the whole app (single file, by design)
script.txt          the user's working score (must be fully timed to open)
skills.md           authoring guide for timed scores
samples/            scores shipped with the app, embedded in the .pyz
tests/              stdlib unittest suite (pure logic, no display)
tools/              build tooling
docs/               requirements and roadmap
recordings/         output mp4s, created on demand (gitignored)
teleprompter.pyz    built single-file archive (gitignored)
```

- `teleprompter.py` — the entire app (library, UI, scroll engine, recorder)
- `tools/build_pyz.py` — stdlib-only build tool: packs `teleprompter.py` and `samples/`
  into `teleprompter.pyz` at the repository root
- `teleprompter.pyz` — the built single-file archive (`python3 tools/build_pyz.py`;
  gitignored)
- `tests/test_teleprompter.py` — stdlib `unittest` for the pure logic (no window, no
  devices)
- `samples/test-script.txt` — the always-available demo score, embedded in the `.pyz`
  and loaded read-only as the **Test script** card
- `script.txt` — one ordinary timing score, not auto-opened or auto-created any more.
  It must carry a positive `[seconds]` prefix on every displayed word and comment to
  open; the checked-in copy is legacy untimed text and will be refused until migrated.
  Open it from the library; reload with `F5`/`L`
- `recordings/` — output mp4s, created on demand, named `YYYY-MM-DD_HHMMSS.mp4`
- `$XDG_STATE_HOME/teleprompter/recents.json` — the recent-script cache (path + last
  opened), best-effort and disposable; never beside the app
- `README.md` — user-facing usage docs
- `skills.md` — the single canonical authoring guide for writing/prompting a strict
  timed score
- `docs/requirements.md` — the user's verbatim requirements for this format plus design
  notes; read it before changing the timing model
- `docs/ROADMAP.md` — the design record and the open work list

## Behavior contract

Keys (captured at window level, capture phase, so buttons never steal Space):

| Key | Action |
|---|---|
| Space | Start / pause scrolling; at the end, restart from top |
| R | Start / stop recording |
| Ctrl+R | Return to the script library; on the library, refresh the recent list |
| Ctrl+O | Open another script with the file picker |
| F / F11 | Toggle fullscreen; Esc exits fullscreen |
| Up / Down | Move the reading line up / down by 2 % (bounds 5 % – 60 %) |
| Shift+Up / Down | Alias for the same reading-line nudge |
| C | Cycle the reading line through its presets (15/25/35/50 % from the top) |
| A | Toggle text alignment (centred lines / flush left) |
| K | Toggle word-by-word karaoke fill |
| M | Toggle mood colours |
| Left / Right | Nudge scroll position; Home/End jump to top/bottom |
| F5 or L | Reload `script.txt` from disk |
| H | Show/hide the HUD and section timer |
| ? or F1 | Show the key map card; any key or click dismisses it |
| Ctrl+Q | Quit (stops recording cleanly first) |

- **Startup and library.** With no script argument the app opens a **windowed** library
  page: recent scripts (newest first, pruned when missing) and an always-available
  **Test script** card below them. Every card shows the script's calculated read time in
  the HUD's `m:ss` form; a file with incomplete timing says `needs timing` instead. A
  script argument opens directly (fullscreen unless `--windowed`). Choosing a card or
  `Ctrl+O` switches the same window to the prompter. An invalid score is refused and the
  current page stays put.
- **Recents.** `recents.json` stores absolute paths plus unix timestamps. Opening a
  script moves it to the front; reopens dedupe by resolved path; the list is capped at
  `RECENTS_MAX` (30). First launch seeds an existing `script.txt` once, without opening
  it. Writes are atomic and best-effort; read times are recomputed from the file for each
  refresh and never cached in `recents.json`.
- **Test script.** `sample_script_text()` reads `samples/test-script.txt` from the source
  tree or, when running the `.pyz`, from the archive with `zipfile`. It is read-only,
  never recorded in recents, and `F5`/`L` re-reads it. `script_read_time()` computes its
  card total with the same `paragraph_plan()` as the prompter, so timed comments count.
- **Switching is blocked while recording/finalizing.** `go_home()` pauses playback,
  leaves fullscreen and refreshes the cards; `Ctrl+R` calls it from the prompter and
  refreshes the list from the library. `Ctrl+O` pauses playback before opening the picker.
- **Word prefixes.** `[seconds]` immediately before a word gives that word its time.
  `{somber|quiet|plain|warm|bright}` (or `{#rrggbb}`) tints from that word on, and
  `{warm: Opening}` also names a theme. Tags persist across words and paragraphs; a
  paragraph containing only tags is a header that sets state for the next one. Every
  displayed word **and comment** needs a positive explicit duration. `[1.5] [look]` is a
  timed comment; a bare `[look]` is a hard error; `[2.0]` alone is a silent beat. Old
  `[mm:ss]` anchors and zero-duration tokens are hard errors. An unknown mood stays
  literal and is warned about. `ScriptTimingError` carries every offending source line.
- **Timing model.** `paragraph_plan(text)` returns `Paragraph(text, is_direction,
  seconds, mood, theme, words, start, markup)` records. `Σ paragraph.seconds` is the
  total; there is no duration argument, no rescaling, no anchors, no `--duration` and no
  estimated fallback. Each `Word` carries its own seconds, clock start, Python character
  offset (`char_start`) and UTF-8 byte offset (`byte_start`) for Pango. `_w` is **clock
  seconds consumed**, `_rate()` is 1, and the HUD badge is the read-only total.
  `--print-timing` prints the same plan and exits non-zero with every timing issue.
- **Karaoke fill.** Spoken words start in neutral grey. The active word fills left-to-right
  from grey to its final colour over exactly its authored duration; finished words stay
  fully lit. `K` toggles the fill (default on): off means spoken text is drawn at full
  brightness. Mood hue is applied per word via foreground-only Pango attributes.
  Comments are a separate visual language: always amber and italic, never left-to-right
  lyrics. An inline comment gets a dark amber Pango background chip; a comment-only
  paragraph gets a smaller monospace `.direction` card with an amber left rule. A comment
  brightens uniformly over its beat instead of filling character by character. `M` does
  not tint comments. No size/weight/underline changes to spoken words — those reflow the
  text. Only the active label is repainted each tick; seeks, toggles and reloads force a
  full repaint.
- **Mood and themes.** Per-word `{mood}` tags are rendered as foreground Pango attributes,
  so CSS mood classes are not used. `M` toggles the tint for spoken words (default on);
  with it off, they fill to white. Comments stay amber. When a theme is named, the HUD
  chip shows the current word's `mood · theme · time left in that theme`; it is hidden
  before the first named theme and updated only when the string changes (the clock rounds
  to seconds, so this is ~1 Hz).
- Total label in the HUD top-right: the calculated sum of the word times. It is not
  clickable and has no presets. A countdown (`1:23 left`) appears while scrolling and turns
  amber under `REMAIN_WARN_S` (30 s) and red under `REMAIN_DANGER_S` (10 s).
- **Section timer.** While the active paragraph is a standalone comment or silent beat
  (`paragraph.is_direction`), a top-centre `.section-card` shows a short title,
  `0:32 left of 0:45`, and an amber progress bar. It is a sibling of the HUD in the
  overlay, so HUD dimming does not fade it; `H` hides it with the HUD. It hides during
  spoken paragraphs, inline comments, and at the end. No script syntax is involved.
- **Reading line**: the height the presenter's eyes rest at, which should be level with
  the camera. Two amber `.cue-bar` bars in the side margins — never over the text, and
  `can_target=False` so they cannot swallow wheel events — plus a `─ 25%` badge in the HUD
  (click to cycle, `C`, `↑/↓` to fine-tune, `--line PCT` to start at a height).
- **Text column**: paragraphs are centred horizontally, at most `COLUMN_RATIO` (0.66) of
  the viewport wide and never narrower than the font-derived side margin; lines are centred
  inside it too (`A` flips to a flush left edge, which some readers prefer for re-anchoring
  at the start of a line). `_apply_layout()` recomputes the column (and the reading line)
  whenever the viewport size changes.
- **HUD** (top-left) drives everything from one state: Record button, a *Ready / Playing /
  Paused / Done* chip, the blinking REC dot + timer, transient status/error messages. While
  playing the HUD fades to 30 % after `HUD_DIM_AFTER_S` seconds; pointer motion or pausing
  restores it, while `H` hides it outright (and hides the section card with it). A hairline
  progress bar along the bottom edge tracks weight consumed, and a red frame rings the
  viewport while recording.
- Recording has three phases — idle → recording → finalizing → idle. While ffmpeg flushes
  the file the Record button is disabled and reads *Finalizing…*, so a quick second press
  cannot start a take whose live UI the previous take's callback would then reset.
- Reaching the end of the script stops playback and shows "Done"; the screen holds with
  the middle of the last line resting on the reading line. Pressing Space there restarts
  from the top (anywhere in the bottom `line_height` band of pixels counts as the end).
- `--print-timing` dumps each paragraph's start and summed time, or every timing issue
  with its source line and non-zero exit status; `--words` adds every word/comment/pause
  with its clock. It exits without opening a window — the way to audit a score.
- `--check` opens the camera and the mic for one second each (same ffmpeg inputs as a
  take, `-f null -`) and exits non-zero on failure — the pre-flight before recording.
  `--size` is validated as even `WIDTHxHEIGHT` at argument-parsing time.

## Architecture notes

- Widget tree: `Gtk.ApplicationWindow` → `Gtk.Stack` { `library` page: a `LibraryPage`
  (`Gtk.Box`, `.library`) with a header + `Open script…`, a `Gtk.FlowBox` of recent
  `.script-card` buttons, an empty state, and a second `FlowBox` holding the
  `.sample-card`; `prompter` page: `Gtk.Overlay` { base: `Gtk.ScrolledWindow`
  (policy NEVER/AUTOMATIC, vertical scrollbar hidden with `get_vscrollbar().set_visible(False)`)
  → `Gtk.Box` (vertical, one wrapping `Gtk.Label` per paragraph: `.script`, plus
  `.direction` for the amber monospace stage-direction card); overlays, bottom to top: the
  reading-line marker (horizontal `Gtk.Box`, `can_target=False`: `.cue-bar` box,
  expanding spacer, `.cue-bar` box, moved with `margin_top = cue_y - bar_height / 2`),
  the `.read-progress` hairline at the bottom edge (`can_target=False`), the HUD `Gtk.Box`
  aligned START (Scripts button, Record, state, mood, timer, message; right side
  countdown / cue / total), the top-centre `.section-card` (`Gtk.Box`, `can_target=False`,
  title + countdown + `.section-progress`), the `can_target=False` red recording frame, and
  the help card (a `Gtk.CenterBox` backdrop — a plain `Gtk.Box` would pack the card against
  the leading edge — with `KEY_HELP` rendered into a `Gtk.Grid`; hidden unless `?`/`F1`) } }.
  Labels wrap to the viewport width; content height lives in the adjustment (`upper`),
  the viewport in `page_size`. Anything that overlays the text must stay `can_target=False`
  so wheel/trackpad events reach the scrolled window. The library is the default page;
  `open_script()` / `open_test_script()` switch to the prompter, `go_home()` switches
  back. The tick loop returns early unless the prompter page is visible.
- Timing model: `paragraph_plan(text)` tokenizes each paragraph into `Word` records.
  `[seconds]` prefixes are clamped to `0 … WORD_MAX_S`; every displayed word and comment
  must supply a positive value. A missing value, an explicit zero or an old `[mm:ss]`
  anchor becomes a `TimingIssue(line, paragraph, kind, text, reason)`, all issues are
  collected, and `paragraph_plan()` raises `ScriptTimingError`. A number alone is a silent
  beat; a mood-only paragraph is a header and needs no timer. `_finish_paragraph()` builds
  the plain display text, Pango markup, Python character offsets (`char_start`), UTF-8
  byte offsets (`byte_start` — Pango's unit), word clocks, and the paragraph's summed
  seconds/start. There is no `_allocate()`, no anchors, no duration argument, no estimate
  and no rescaling. `--print-timing` reuses the same plan for starts/total and reports
  every issue with its source line, exiting 1.
- Section timer: `_apply_script()` builds `paragraph_starts`. The pure helper
  `section_state(plan, now, starts)` returns the active paragraph only when it is
  `is_direction` (a standalone comment or silent beat), plus elapsed/remaining/progress;
  `section_title()` strips brackets and falls back to `Hold`. `_sync_section()` runs each
  tick, hides on spoken paragraphs/inline comments/end, updates the title only when the
  section index changes, the countdown only when its text changes, and the progress bar
  every tick. The `.section-card` lives outside the HUD, so HUD dimming does not affect it;
  `H` calls `_sync_section(force=True)` after toggling the HUD. No script syntax changes.
- `_rebuild_bands()` measures each label (`child.measure(VERTICAL, width)`, recomputed on
  a dirty flag set by the adjustment's `changed` signal). Pango's `layout.get_lines()`
  gives visual-line **byte** ranges and `measured_height / line_count` gives their centres.
  Each word's `byte_start` selects its visual line; its knot position is
  `line_center - cue_y` and its weight is the word's seconds. `Timeline.rebuild_entries()`
  owns `knots`/`cum`; repeated positions are legal and represent one line dwelling for
  several words. The first visual line is pinned to position 0 so it starts exactly on the
  reading line. `_apply_layout()` pads the content with `cue_y - half_line` above and the
  rest of the viewport below; the last line centre lands on the reading line at full
  weight. The table does not depend on the cue height; moving the line only re-pads the
  content, never the reader's place in the text.
- Karaoke painting: `_paint_word()` emits `Pango.AttrList` runs using **byte** offsets
  (`word.byte_start + len(prefix.encode())`). Spoken words when `K` is on are grey before
  their clock, the active word gets one foreground attr per character mixed from
  `KARAOKE_GRAY` to its lit colour (so the fill sweeps left-to-right), and completed words
  get one full-word attr. Comments use a separate branch: always `COMMENT_DIM` → `COMMENT_LIT`
  amber with a **uniform** progress ramp over their clock, italic, and (only when inline)
  a `COMMENT_BG` background attr for a chip. Comment-only labels get the CSS `.direction`
  card — smaller monospace, amber border/background/padding — while inline comments stay
  in the spoken font to avoid reflowing the paragraph. `_lit_colour()` returns amber for
  comments and mood/neutral white for spoken words. `_sync_karaoke()` bisects
  `flat_word_clocks`, repaints the old/new label on a word boundary and the active label
  every tick while the clock moves. `_paint_all()` handles load, seeks, toggles and other
  forced repaints. Never add bold, size or weight attrs to spoken words: those reflow the
  text and move the measured lines. CSS mood classes are not used.
- Scrolling: a ~60 Hz `GLib.timeout_add` writes the float position into the scrolled
  window's `vadjustment`. The master timeline is **weight consumed** from a monotonic
  clock anchor (`_w = anchor_w + (now - anchor_t) * total_weight / duration`), mapped to
  pixels with `pos_from_weight()` and back with `weight_from_pos()`; since
  `duration == total_weight`, the rate is 1 and `_w` reads as clock seconds. Re-anchored on
  play/pause/seek — drift-free, and resizing never disturbs the time progress.
  `_adopt_scrolled_change()` picks up wheel/trackpad moves as a seek in *both* states
  (while playing the read continues from the new place); the check compares against
  `_adj_written` (the last value the app itself wrote) so programmatic seeks from
  arrows/Home/End are never undone by the next tick, and ticks where `_apply_layout()` ran
  skip adoption so resize clamping is not mistaken for a scrub. Because several words
  share one line's position, a user scrub to that position resolves to the line's arrival
  weight; playback itself is not affected. The final paragraph has real travel: its last
  line rides up onto the reading line, where the ending beat holds.
- Text size: ~5.5 % of monitor height, computed once at startup; the base margins and
  spacing scale with it, while the side margin of the centred column follows the viewport
  width (`COLUMN_RATIO`). CSS is built as a string at runtime (font size depends on the
  monitor). `LINE_HEIGHT_RATIO` (1.35) feeds both that CSS and the half-line offset of the
  reading line — keep the two in sync.
- Keys: `Gtk.EventControllerKey` on the window, `CAPTURE` phase. Toggle keys (incl. `C`,
  `?`/`F1` and `F11`) ignore auto-repeat (< 0.35 s re-press). Arrow keys are allowed to
  repeat, so holding `↑/↓` sweeps the reading line. While the help card is open any key
  dismisses it and is swallowed.
- Recording: `subprocess.Popen(..., stdin=PIPE, stderr=PIPE)` + a daemon thread
  draining stderr (bounded deque). A tick check notices ffmpeg dying on its own
  (e.g. camera busy) and surfaces the most informative line via `pick_error_line()`
  (ffmpeg prints the specific complaint first, generic summaries after). Stop runs off
  the UI thread and reports back via `GLib.idle_add`; the window's `_rec_phase` machine
  (`idle`/`recording`/`finalizing`) plus `_sync_rec_ui()` is the only writer of the
  record widgets. Window close (`close-request`) stops recording synchronously so files
  are always finalized.
- Screensaver/idle is inhibited (`Gtk.Application.inhibit`, IDLE flag) while
  playing or recording; uninhibited otherwise. On Wayland, GTK ≥ 4.24 implements this
  with `zwp_idle_inhibit_manager_v1` (Sway honours it — verified with a private
  `swayidle`), so no portal or `systemd-inhibit` is involved; `swayidle` ignores logind
  inhibitors, so do not "fix" this by switching to either. `GDK_DEBUG=no-portals` is set
  before `import gi` to stop GDK's startup portal probe. `_update_inhibit()` must be
  called from every place either state changes — including the end of a take, or the
  cookie leaks and the screen stops blanking.
- CSS gotcha: `.hud label { color: #cfcfcf }` outranks a bare `.rec-on` / `.error` /
  `.warn` class on a label, so state colours are written as `.hud label.error` etc.
  Keep the descendant selector when adding states. Mood colours are per-word Pango
  foreground attributes now, not CSS classes. `.direction` provides the amber monospace,
  tinted-card style for comment-only paragraphs; its Pango foreground attrs override the
  CSS text colour. Inline comments stay in the spoken font and get only a Pango background
  chip, so they never reflow the paragraph.
- Packaging: `tools/build_pyz.py` stages `teleprompter.py`, `samples/*.txt` and a
  generated `__main__.py`, then calls `zipapp.create_archive(...,
  interpreter="/usr/bin/env python3", compressed=True)` and marks it executable. It is
  build tooling, not part of the app. Paths are resolved from the repository root
  (`Path(__file__).resolve().parent.parent`), so the output is always
  `./teleprompter.pyz`, next to the app. Inside the archive `__file__` points into the
  zip (a file, not a directory), so `_data_dir()` resolves the data directory beside
  `sys.argv[0]`: `script.txt` and `recordings/` live next to the `.pyz`, and a
  plain-source run is unchanged. `sample_script_text()` detects the archive and reads
  `samples/test-script.txt` with `zipfile`, so the test script is always present without
  being written beside the `.pyz`. Flags: `[output.pyz]`, `--force`, `--run [args…]`;
  the staleness check covers `tools/build_pyz.py`, `teleprompter.py` and every
  `samples/*.txt`.

## Verify changes

```sh
python3 -m py_compile teleprompter.py tools/build_pyz.py tests/test_teleprompter.py
python3 -m unittest discover -s tests -v      # pure logic (no display needed)
python3 teleprompter.py --print-timing samples/test-script.txt
python3 teleprompter.py --print-timing --words samples/test-script.txt
python3 teleprompter.py --print-timing my-score.txt  # exits 1 on missing timing
python3 teleprompter.py --check                # camera + mic open for 1 s each
python3 teleprompter.py --windowed             # launches windowed for quick checks
python3 tools/build_pyz.py --force && ./teleprompter.pyz --print-timing samples/test-script.txt
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate \
  -of csv recordings/<newest>.mp4              # expect h264 1280x720 30/1 + aac
```

- A GUI can be launched from the agent shell (Wayland session is reachable), and the
  window's methods can be driven from a throwaway `GLib.timeout_add` script: `toggle_play()`,
  `toggle_recording()`, `toggle_spotlight()`, `toggle_mood()`, `show_help()`,
  `open_script()`, `open_test_script()` and `go_home()` make the interaction code testable
  without a keyboard. Set `XDG_STATE_HOME` to a throwaway directory before importing the
  module so the real `recents.json` is untouched. `grim` is installed for screenshots;
  pip/PIL are not, so measure pixels with `GdkPixbuf` if a rendering detail needs checking.
- After touching the library or recents, launch `--windowed` and check: the stack starts
  on `library`, every existing recent becomes one card, missing files are dropped, the
  sample card sits below them and reads `0:23 · Always available`, each valid recent shows
  its computed time before `Opened …`, an invalid one says `needs timing`, an invalid
  card/list click does not switch pages, `open_test_script()` sets `is_sample` and a plan,
  `open_script(path)` moves that path to the front of `window.recents` and writes
  `recents.json`, `go_home()` returns to `library`, and an open/refresh does not disturb
  the prompter's scroll state. Also run `python3 tools/build_pyz.py --force` and confirm
  `python3 -m zipfile -l teleprompter.pyz | grep samples` lists the test score.
- After touching the scroll engine, sanity-check `window.timeline` in a live window: one
  knot per word plus the origin, `margin_top + margin_bottom == page_size`,
  `margin_start == margin_end` with the column at most `COLUMN_RATIO` of the width,
  `pos_from_weight(total_weight) == knots[-1]` (the last line centre on the reading line),
  positions monotone in weight, and repeated positions exactly where words share a line.
- After touching karaoke, verify in a live window: at `_w == 0` the first spoken word's
  attrs are all `KARAOKE_GRAY`; a spoken word at half its time has multiple per-character
  foreground attrs. A timed comment instead has **one** full-word foreground attr that
  moves uniformly from `COMMENT_DIM` at its start through a mix at half to `COMMENT_LIT` at
  its end, and the next word's clock is exactly 1.5 s later. An inline comment also has a
  `COMMENT_BG` background; a standalone `.direction` comment does not (CSS supplies the
  card). A comment-only label has the `.direction` CSS class and should measure with the
  smaller monospace font. Check a word after an em dash / accented text uses its **byte**
  range, not its character range. `K` off must leave no grey foreground attr; `M` off must
  make spoken lit words neutral but leave comments amber. A paint must not change
  `adj.get_upper()`. `Σ plan.seconds == timeline.total_weight == window.duration` is the
  timing invariant.
- After touching the section timer, verify `section_state()` on `icpnaDemo.txt`: the line-9
  `[45.00] [Slide 1 …]` paragraph starts at 45 s remaining, is at 22.5 s remaining at its
  midpoint, and the following spoken paragraph returns `None`; a silent beat returns a
  section named `Hold`; an inline comment returns `None`. In a live DP-2 window the
  `.section-card` appears for the 45 s wait, shows the title/`0:32 left of 0:45`/bar,
  disappears on the next spoken paragraph, is absent while the HUD is hidden, and stays
  visible when `.hud.dimmed` is applied.
- Real keyboard input cannot be simulated in this environment; ask the user to verify
  Space/R behavior after changes to interaction code, the K/M toggles after touching the
  karaoke or mood paths, and Ctrl+R / Ctrl+O / card clicks after touching the library
  or file picker.
- Startup is quiet: `GDK_DEBUG=no-portals` suppresses the old `Gdk-WARNING ... Cannot
  get portal org.freedesktop.portal.Inhibit version` probe. If it reappears, a
  `GDK_DEBUG` value can no longer be appended to (check the environment); inhibition
  itself is unaffected, because GTK uses the Wayland idle-inhibit protocol. Verify:
  `swaymsg seat - cursor move 1 0` counts as input, then
  `swayidle -w timeout 4 'echo IDLE'` fires when idle but stays silent while the app
  plays or records.
- In `--windowed` mode the window fills the screen: the session compositor tiles new
  windows and ignores the default size. Not a bug.
