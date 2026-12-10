# ADR-0009: Bound windows are hidden from the taskbar via ITaskbarList, opt-in

**Status:** Accepted · 2026-09-04

## Context
Taskbar crowding is a founding problem (PRD problem 2), but nothing in the design removes the WT buttons — six terminals still mean six taskbar entries (or one crowded group). Options considered:

1. Write our own terminal and own the windows — total control, absurd cost, and a non-goal (we sit *above* WT).
2. Set `WS_EX_TOOLWINDOW` on the foreign WT window — removes the button, but also removes the window from Alt-Tab, and mutating another process's window styles is fragile (WT/DWM can reset or misrender).
3. `ITaskbarList::DeleteTab(hwnd)` — asks the shell to drop the button. The window is untouched: still visible, still in Alt-Tab, still fully functional.

## Decision
- One global `hideFromTaskbar` flag in the registry, **default off**. Not per-terminal: the point is killing sprawl wholesale, and the strip/hotkeys are the switching surface for every bound terminal anyway.
- When on, `DeleteTab` is applied at bind time (launch, recovery, adopt) and `AddTab` restores the button on unbind, on the flag turning off (hot reload), and on Switchboard exit. Unbound WT windows are never touched.
- Explorer restarts recreate all buttons; we listen for the shell's `TaskbarCreated` broadcast and re-apply (colors too — DWM attributes are also lost).
- The COM interface lives in `NativeMethods.cs` (invariant 2) behind a typed wrapper, `TaskbarVisibility`, on the `FrameColorizer` pattern: UI-thread only, failures logged, never thrown.

## Consequences
- A minimized hidden window is reachable only through Switchboard or Alt-Tab. That is the product working as intended, but it is why the flag defaults off.
- If Switchboard crashes, buttons stay hidden until the next Explorer restart or Switchboard relaunch. Windows remain fully usable meanwhile.
- On Windows 11 "combine taskbar buttons" the sprawl is already one icon; this flag mainly serves "never combine / show labels" setups.

## Amendment (2026-11-27): on by default
Switchboard is now a dock and launcher for its own private terminal host (ADR-0021), so every
bound window is one Switchboard launched, and the strip, rail, switcher and jump keys are the way
to reach it. A taskbar button per terminal is the sprawl this product exists to remove.

- `hideFromTaskbar` now defaults to **true**. New installs (ADR-0025 writes every default on
  first run) and files without the key get it on.
- No migration. Every file written since 0.1.4 already holds an explicit value, and "chose off"
  cannot be told apart from "never touched it", so existing files keep what they say.
- Changing the flag in Settings now re-applies to every bound window at once. Before this, the
  settings save muted the hot reload that did the re-apply, so it reached only later binds.
- The consequence above stands and is accepted: while Switchboard is not running, a hidden,
  minimized terminal is reachable only through Alt-Tab.

## Amendment (2026-12-09): off by default, and it hides from Alt+Tab too
The Decision assumed `DeleteTab` leaves the window in Alt+Tab. On Windows 11 it does not: with
the flag on, bound terminals are missing from Alt+Tab, and they return when it is turned off
(checked by hand on 10.0.26300). Windows builds both lists from the same window list, so no
call hides a window from one and keeps it in the other. Taking over Alt+Tab with a low-level
keyboard hook was rejected: it would replace the Windows switcher for every app, Windows drops
the hook silently if our UI thread stalls, and security tools treat such a hook like a keylogger.

- `hideFromTaskbar` defaults to **false** again. Losing Alt+Tab without being told costs more
  than taskbar clutter, and Windows 11's "combine taskbar buttons" already folds the terminals
  into one icon.
- The setting reads "Hide bound windows from the taskbar and Alt+Tab", so the cost is stated.
- No migration, for the reason in the first amendment: existing files keep what they say.
- The first amendment's consequence is now worse than written: with the flag on, a hidden window
  is reachable only through Switchboard, even when it is not minimized.
