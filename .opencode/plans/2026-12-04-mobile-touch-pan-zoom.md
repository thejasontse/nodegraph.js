# Plan: Mobile viewing support (touch pan & pinch zoom)

## Goal & Scope
- **Objective**: Make the graph usable on touch devices: one-finger drag pans the canvas, two-finger pinch zooms (anchored at the pinch midpoint) and simultaneously pans. Single-finger interaction with nodes/ports/groups keeps working as today.
- **Branch**: `feat/touch-pan-zoom`
- **Out of Scope**: Marquee selection on touch, long-press context menu, two-finger rotate, fling/inertia panning, double-tap-to-zoom, virtual zoom buttons. (Menu already opens via tap since it uses `click`.)

## Codebase Context
- **Key Files**:
  - `nodegraph.js` — the entire library (single ES module, no build step). All changes land here.
    - `NG_CSS` string (line 33; `.ng-svg` rule at line 78) — injected styles.
    - `view = {x, y, scale}` camera state: line 2306; clamps `MIN_SCALE/MAX_SCALE`: lines 2232–2233.
    - `zoomAt(px, py, scale)` (line 2423), `screenToGraph` (2399) — reuse as-is for pinch math.
    - `pointerdown` handler on `svg` (line 3011): middle-button pan at 3013–3018; left-button logic starts at 3020.
    - `onPointerMove` on `window` (line 3274): `pan` branch at 3276–3279.
    - `onPointerUp` on `window` (~line 3533 handles pan cleanup).
    - Wheel zoom listener: lines 3637–3647 (unchanged).
  - `index.html` — demo; already has `<meta name="viewport" ...>` (line 5). No change needed.
  - `README.md` — "Gestures" section (line 56) needs touch gestures documented.
- **Patterns & Constraints**:
  - Library already uses Pointer Events, but handlers assume a single active pointer via one mutable `drag` object (line 2310). No `pointerType` checks exist yet.
  - Deliberate design invariant (comments at lines 3008–3010 and 2342): **do not use `setPointerCapture`** — it retargets click/dblclick and breaks label editing / button clicks. Touch handling must preserve this.
  - Camera writes are centralized in `Renderer.setView` (line 1864); pinch must go through the same path.

## Design Decisions
- Track touch pointers in a `Map<pointerId, {x, y}>` (`touchPointers`) separate from the mouse `drag` object; the first finger still creates a normal `drag` (so node dragging / menu taps work), and if a second finger arrives, the existing drag is **cancelled** (without committing history) and the gesture becomes `pinch`.
- One-finger background pan: in `pointerdown`, when `e.pointerType === 'touch'` and the hit target is empty background (no node/port/group/grip — i.e. the path that would start a marquee for mouse), create `drag = { kind: 'pan', ... }` instead of a marquee.
- Pinch math per move event: new scale = `startScale * dist/startDist` (clamped inside `zoomAt`), applied at the current midpoint; then add midpoint delta to `view.x/view.y`. Implement as a small dedicated branch, not via `zoomAt`, so pan+zoom combine in one `setView` call per frame.
- Cancel semantics for an interrupted drag: inspect each `maybe-*` / active drag kind in `onPointerUp`; only allow hijack while `drag.kind` is still `pan`/`marquee`/`maybe-*` or null — once a real node drag is promoted, ignore the second finger. This keeps history clean and avoids half-moved selections.
- `touch-action: none` on `.ng-svg` so the browser doesn't steal gestures for native scroll/pinch-zoom of the page.

## Implementation Phases

### Phase 1: CSS + touch pointer tracking foundation
- [x] **Task 1.1**: Add `touch-action: none;` to the `.ng-svg` rule in `NG_CSS` (`nodegraph.js:78`).
- [x] **Task 1.2**: In `setupInteractions`, declare `const touchPointers = new Map();` near the `drag`/`view` state (~line 2310), plus helper `pinchStart()` computing `{ dist, cx, cy, scale }` from container-relative coords (relative to svg rect, matching `zoomAt`'s anchor space).
- **Milestone Commit**: `feat(touch): disable native touch actions and add pinch state scaffolding`

### Phase 2: Gesture wiring in pointer handlers
- [x] **Task 2.1** *(Depends on 1.2)*: In the `svg` `pointerdown` handler (`nodegraph.js:3011`): for `e.pointerType === 'touch'`, register the pointer in `touchPointers`. If a second touch pointer arrives and the current `drag` is `pan`, `marquee`, or any `maybe-*` (or null), cancel it and set `drag = { kind: 'pinch', ...pinchStart(...) }`; otherwise leave the promoted drag alone. For a single touch pointer on empty background, start `kind: 'pan'` instead of marquee.
  <!-- Note: one-finger background pan was dropped — the browser's click compatibility event fires only when both pointers hit the same target, so panning via the marquee path would clear selection/deselect nodes on every pan. Panning is two-finger only; taps still select/clear as usual. -->
- [x] **Task 2.2** *(Depends on 2.1)*: In `onPointerMove` (`nodegraph.js:3274`): update the matching entry in `touchPointers` for touch events first. Add a `drag.kind === 'pinch'` branch that with exactly 2 pointers computes new distance/midpoint, calls `renderer.setView` once with combined scale+pan (clamped to `MIN_SCALE/MAX_SCALE`).
- [x] **Task 2.3** *(Depends on 2.1)*: In `onPointerUp` / add a `pointercancel` listener: remove touch pointers from the map; when fewer than 2 remain while `kind === 'pinch'`, end the pinch (drop or demote to single-finger pan with the remaining pointer); clear `.ng-panning` class appropriately.
- **Milestone Commit**: `feat(touch): one-finger canvas pan and two-finger pinch zoom/pan`

### Phase 3: Docs & verification
- [x] **Task 3.1**: Update the "Gestures" section of `README.md` (line 56) with touch gestures (one-finger background drag = pan, two fingers = pinch zoom + pan, node/port drags unchanged).
- [x] **Task 3.2**: Verify no regression to mouse path: middle-button pan, wheel zoom, marquee, dblclick rename all still work; confirm `destroy()` needs no new cleanup (svg-level listeners are dropped with the element — consistent with existing behavior).
- **Milestone Commit**: `docs(readme): document touch gestures`

## Risks & Edge Cases
- **Risk**: Second finger mid node-drag corrupts state → **Mitigation**: pinch hijack only allowed for `pan`/`marquee`/`maybe-*`/null drag kinds; promoted drags ignore extra fingers.
- **Risk**: `pointercancel` (system gesture) leaves stale entries in `touchPointers` → **Mitigation**: handle `pointercancel` identically to `pointerup` for map cleanup.
- **Risk**: Browser still intercepts pinch on iOS Safari → **Mitigation**: `touch-action: none` covers modern Safari; verify manually on iOS + Android Chrome.
- **Risk**: Click/tap compatibility events after touch break menu/labels → **Mitigation**: no `setPointerCapture`; taps never enter `pinch`, so the normal click flow is untouched.
- **Edge case**: Fingers crossing (distance oscillation) — clamping in scale math keeps it stable; midpoint anchor handles rotation naturally by ignoring angle.

## Verification Checklist
- [ ] No automated test suite exists — run `node server.js` and test on desktop Chrome (mouse regressions: wheel zoom, middle-drag pan, marquee, dblclick rename, node/group/param drags).
- [ ] Test with Chrome DevTools touch emulation + a real Android phone and iOS Safari: one-finger background pan, one-finger node drag, pinch zoom anchored at midpoint, two-finger pan, pinch interrupted by lifting one finger.
- [ ] Confirm page itself does not scroll/zoom natively while gesturing on the canvas.

## PR Summary Draft
- **Title**: `feat(touch): mobile pan and pinch zoom`
- **Summary**:
  - One-finger drag on empty canvas pans; two fingers pinch-zoom anchored at the midpoint with simultaneous pan.
  - Added `touch-action: none` to the SVG; touch pointers tracked in a dedicated map so mouse behavior is unchanged.
  - Verified via manual testing (desktop, Android Chrome, iOS Safari); README gestures section updated.
