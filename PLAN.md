# Plan: Fix touch pan / pinch on iOS Safari

## Goal & Scope
- **Objective**: Make one-finger canvas pan and two-finger pinch-zoom work on iPhone (iOS Safari / any WebKit browser), without regressing Android, desktop mouse, or touch behavior that already works.
- **Branch**: `fix/ios-touch-detection`
- **Out of Scope**: Adding `user-scalable=no` to the demo's viewport meta (iOS ignores it anyway), fling/inertia panning, touch marquee, long-press menu, automated test framework.

## Root Cause (confirmed by device testing)
Reported on iPhone: **(a)** one-finger drag draws a **marquee selection** instead of panning, **(b)** pinch **zooms the whole browser window** instead of the graph. Tap-to-select works.

Both symptoms prove the same thing: on iOS the `e.pointerType === 'touch'` checks never match, so every touch-gesture branch is skipped and the events fall through to the *mouse* paths:

- `nodegraph.js:3078` — `pointerdown`: `if (e.pointerType === 'touch')` gates finger tracking **and** two-finger→pinch promotion. Skipped ⇒ the browser keeps the two fingers and pinch-zooms the page.
- `nodegraph.js:3318` — empty-canvas branch: `if (e.pointerType === 'touch')` starts `drag = { kind: 'pan', touch: true }`. Skipped ⇒ falls through to `drag = { kind: 'marquee' }` (line 3329).
- Tap-to-select still works because node selection (`nodegraph.js:3223-3240`) doesn't depend on `pointerType` — consistent with the report.

Android Chrome reports `pointerType: 'touch'` correctly, which is why everything works there. The iOS browser in question reports a non-`touch` `pointerType` (a WebKit pointer-event quirk), so **touch detection must not rely on `pointerType` alone**.

Secondary issue: `touch-action: none` is set only on `.ng-svg` (`nodegraph.js:83`, an SVG element). iOS Safari does not reliably honor it there — hence native page scroll/pinch-zoom stealing gestures. There is also no `touchmove` `preventDefault` fallback (the standard iOS belt-and-braces).

## Codebase Context
- **Key Files**:
  - `nodegraph.js` — the entire library (single ES module, no build step, CSS injected via `NG_CSS`). All changes land here:
    - `NG_CSS` `.ng-svg` rule (~line 78) and `.ng-graph` rule (~line 36) — add `touch-action: none` to the HTML container too.
    - `setupInteractions()` (~line 2307) — `touchPointers` map, `pinchStart()`, `pointerdown` handler (~line 3074), `onPointerMove` (~line 3384), `endPointer` (~line 3658), listener wiring (~line 3752), `destroy()` (~line 3988).
  - `server.js` / `index.html` — demo harness (`node server.js`); no changes expected.
- **Patterns & Constraints**:
  - **No `setPointerCapture`** (deliberate invariant, comment at ~line 3071): capture retargets click/dblclick and breaks label editing.
  - Pointer listeners live on `window` (`pointermove`/`pointerup`/`pointercancel`); svg-level listeners die with the element, but window listeners **must** be removed in `destroy()`.
  - Editor/menu HTML elements are appended to the **container**, not the svg — a `touchmove` preventDefault scoped to the svg cannot break the label input.
  - Touch pan uses `clampTouchPan()` and pinch uses `pinchStart()` — reuse as-is.

## Implementation Phases

### Phase 1: Reliable touch detection (independent of `pointerType`)
- [x] **Task 1.1**: Add native touch tracking in `setupInteractions` (`nodegraph.js` ~line 2327):
  - `const nativeTouches = new Set();` plus `touchstart` / `touchend` / `touchcancel` listeners on `svg` (touch events fire **before** pointer events, so the flag is set in time).
  - Helper `const isTouchLike = (e) => e.pointerType === 'touch' || nativeTouches.size > 0;`
  - Replace every gesture-relevant `e.pointerType === 'touch'` check with `isTouchLike(e)`: pointerdown finger-tracking/pinch-promotion (~3078), paramrow select-first (~3207), node select-first (~3237), group select-first (~3309), empty-canvas pan vs marquee (~3318).
  - Update `touchPointers` bookkeeping in `onPointerMove` / `endPointer` to use the same helper (so cleanup still runs when `pointerType` lies).
- [x] **Task 1.2**: In `endPointer`/`destroy`, also clear `nativeTouches` on `touchcancel`/`touchend` (Task 1.1 listeners handle it; verify no stale entries after an interrupted gesture). *(Depends on 1.1)*
- **Milestone Commit**: `fix(touch): detect touches via native touch events, not pointerType alone`

### Phase 2: Stop iOS from stealing the gesture
- [x] **Task 2.1**: `NG_CSS` (`nodegraph.js` ~line 36): add `touch-action: none;` to the `.ng-graph` rule (HTML element — reliably honored by iOS Safari), keep the existing `.ng-svg` rule. *(Depends on nothing)*
- [x] **Task 2.2**: Add a non-passive `touchmove` listener on `svg` that calls `e.preventDefault()` whenever at least one touch is down (`nativeTouches.size > 0`). This blocks iOS page scroll/bounce and page pinch-zoom while the graph owns the gesture, and prevents `pointercancel` mid-pan. Register/unregister alongside the pointer listeners (~line 3752 and `destroy()` ~line 3992). Editor input lives in the container, not the svg, so text editing is unaffected. *(Depends on 1.1)*
- **Milestone Commit**: `fix(touch): disable native page scroll/pinch-zoom on iOS canvas`

### Phase 3: Verification & cleanup
- [x] **Task 3.1**: Manual regression pass (see checklist): desktop mouse (marquee, middle-drag pan, wheel zoom, dblclick rename, node/group/param drags), Android Chrome touch (pan, tap-select-then-drag, pinch), iPhone (pan, pinch zooms graph only, tap-select-then-drag, label editing via double-tap).
- [x] **Task 3.2**: Update README "Touch" gesture note only if behavior/docs drift (expected: none — documented behavior finally matches on iOS). Remove any temporary debug logging.
- **Milestone Commit**: `docs(readme): note iOS touch fix` (only if 3.2 changes anything)

## Risks & Edge Cases
- **Risk**: `preventDefault` on `touchmove` breaks something that relies on native touch scrolling → **Mitigation**: listener is scoped to the `svg`; editor/menu are container children. Verify label editing and menu taps on iOS.
- **Risk**: `nativeTouches.size > 0` misclassifies a fast mouse click if a stale touch entry leaks (e.g. `touchcancel` missed) → **Mitigation**: clear the set on both `touchend` and `touchcancel`; mouse-only devices never populate it, so desktop is untouched.
- **Risk**: pinch hijack now triggers where it previously didn't on iOS (second finger during a one-finger pan) → **Mitigation**: that's the intended behavior and matches Android; hijack rules (`pan`/`marquee`/`maybe-*` only) are unchanged.
- **Risk**: iOS accessibility page-zoom is blocked inside the canvas → **Acceptable**: standard for canvas editors (the graph provides its own zoom); page zoom still works outside the graph.

## Verification Checklist
- [x] `node --check nodegraph.js` (syntax check — no build step, no test suite in repo)
- [x] `node server.js` → desktop Chrome/Firefox: marquee, middle-drag + Alt-drag pan, wheel zoom, dblclick rename, node/group/param drags all unchanged
- [x] Android Chrome: one-finger pan, tap→drag node, two-finger pinch zoom (graph only)
- [x] iPhone Safari: one-finger pan (no marquee, no page scroll/bounce), pinch zooms the graph only, tap-select then drag node, double-tap rename, right… (no right-click; menu via double-tap on empty canvas)
- [x] Interrupted gestures (incoming call / system swipe) leave no stuck `ng-panning` class or stale `nativeTouches` entries

## PR Summary Draft
- **Title**: `fix(touch): make pan and pinch work on iOS Safari`
- **Summary**:
  - Touch gestures were gated on `e.pointerType === 'touch'`, which iOS WebKit doesn't reliably report; touches fell through to the mouse paths (drag drew a marquee, pinch zoomed the page). Touches are now detected via native `touchstart`/`touchend` listeners as well.
  - Added `touch-action: none` on the container and a non-passive `touchmove` preventDefault so iOS can't steal the gesture for page scroll/pinch-zoom.
  - Verified manually on desktop, Android Chrome, and iPhone Safari; mouse paths unchanged.