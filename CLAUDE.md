# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page mobile-first web app that tracks the on-call schedule for a group of PGY-2 orthopedic
surgery residents (BAMC, AY 2026–27). The entire app — markup, CSS, and JS — lives in one file:
`index.html`. There is no build step, no package manager, no bundler, and no test suite. Edit the
file directly and open it in a browser (or push to a static host) to see changes.

Data syncs live across devices via a Firebase Realtime Database; there is no backend server or API
of its own.

## Development

- No install/build/lint/test commands exist — this is a static file with a single inline `<script type="module">`.
- To develop: open `index.html` directly in a browser, or serve the directory with any static file
  server (e.g. `python3 -m http.server`) since it's loaded as an ES module and some browsers block
  `file://` module imports.
- The password gate (see below) blocks the UI on load — enter the value of `CORRECT_PW` to get past
  it during manual testing.
- There's no automated way to verify changes; manually exercise the five tabs (Next 30, My Calls,
  Full Schedule, Coverage, Rotations) and the edit modal after any change.

## Architecture

### Single-file, no-framework rendering

There is no framework. `render()` rebuilds `#app`'s entire `innerHTML` from current in-memory state
on every state change, then `attachEvents()` re-binds all DOM listeners (tab clicks, row clicks,
modal buttons, etc.). Each tab has its own `*HTML()` function (`upcomingHTML`, `mineHTML`,
`scheduleHTML`, `coverageHTML`, `rotationsHTML`) that returns a template-literal HTML string; `render()`
picks one based on the `view` module-level variable. Always call `render()` (not manual DOM patches)
after mutating state, and always escape any user-facing text with `esc()` before interpolating it
into HTML.

### Data model: seed + overrides

- `SEED` is a large hardcoded array of `{date, person, unavailable, comment}` entries — the baseline
  schedule for July 2026 through June 2027. It's checked into the file and edited by hand/commit,
  not through the UI.
- `overrides` is a `{date: {person, comment, unavailable}}` map synced live from Firebase at
  `callschedule/overrides`. It represents user edits made through the modal.
- `applyOverride(seed, ov)` merges the two: an override field set to `""` means the user explicitly
  cleared that field (rendered as empty), while a field simply absent from the override means
  "inherit from seed." This distinction matters — Firebase drops keys whose value is `null`, so the
  save path deliberately writes `""` instead of `null` to make a clear durable (see `modal-save`
  handler and the comment above `applyOverride`).
- `merged()` / `getMerged(date)` are the read paths every view uses; never read `SEED` directly when
  displaying data.

### Firebase sync

Firebase config (`firebaseConfig`, including `apiKey`) is embedded directly in the client script —
this is normal for Firebase web apps (access is controlled by Realtime Database security rules, not
by hiding the key). `initFirebase()` subscribes to `callschedule/overrides` via `onValue` and
re-renders on every remote change, so multiple devices editing the schedule stay in sync live.
`syncStatus` (`connecting`/`live`/`saving`/`error`) drives the badge in the header.

### Resident rotations and call coverage rules

- `RESIDENT_ROTATIONS` hardcodes each resident's rotation (Tumor, Foot & Ankle, SAMMC-Trauma,
  Sports, Peds BAMC) per two-month academic block, keyed by `YYYY-MM` (the first month of each
  block). `resRot(person, date)` looks up a person's rotation for whatever month a date falls in.
- `DAY_RULES` encodes which rotation(s) "own" call on each day of the week (e.g. Tue/Fri are
  Trauma; Sun/Wed split Peds + Foot & Ankle; Mon/Thu/Sat split Sports + Tumor). The Coverage tab
  (`coverageHTML`) cross-references `DAY_RULES` against `RESIDENT_ROTATIONS` for a selected 2-month
  block to show expected owners per weekday — this is derived/computed, not stored data.
- When resident rotation assignments or the block schedule change for a new academic year, update
  `RESIDENT_ROTATIONS` (and the `MY_BLOCKS`/`COVERAGE_BLOCKS`/`BLOCKS` block-label arrays, which are
  duplicated in three view functions and must stay in sync with each other and with the rotation
  keys).

### Password gate

A simple client-side gate (`CORRECT_PW`, checked in `attemptUnlock()`) blocks rendering until the
correct password is entered; the unlocked state persists via `localStorage.appUnlocked`. This is
obscurity, not real access control — Firebase database rules are the actual security boundary for
the data itself.

### Holidays

`HOLIDAYS` is a hardcoded `{date: {icon, name}}` map (federal holidays + resident birthdays) shown
as annotations on schedule rows and in the edit modal; it needs manual updates for new dates/people.

### PWA-ish install banner

There's no manifest.json or service worker. "Install" support is just the `apple-touch-icon`/
`theme-color` meta tags plus an in-app banner (`installBannerHTML`) that tells iOS Safari users to
use "Add to Home Screen" manually; dismissal is stored in `localStorage.installBannerDismissed`.
