# Engineering notes

How cursorblur got from a working prototype to v0.1.4: the issues found while using it
every day, what caused them, and how each fix was verified.

Most of these never showed up in a quick test. They appeared only in a packaged app,
at the edge of a control, or at one specific mouse speed.

---

## Rendering

### Hitches, gaps and kinks seen in a slow-motion video · v0.1.4

**Symptom.** In a slow-motion phone video of the screen, the trail still broke into
pieces, turned corners like a polygon, and the cursor hitched now and then, worse when
the Mac was busy.

**What the video showed.** Frame by frame, each display frame drew a short, nearly
straight dark segment, and its direction changed from one frame to the next. Between
some frames the trail didn't cover the distance the cursor had moved, and the segment
length varied from frame to frame: the app wasn't producing frames at an even pace.

**Measured.** Per-frame timing was added to the debug log: frame gaps, late frames,
work per frame, split by stage. While the cursor moved:

| | v0.1.3 | after fix |
|---|---|---|
| work per frame (avg) | 1.4–4 ms | 0.02 ms |
| drawing spikes | up to 20 ms | < 0.1 ms |
| late frames, normal use | ~1 per second | 0 |
| late frames, all CPU cores busy | gaps up to 30 ms | 0 |

**Causes and fixes.**
- **Blurred sprites built inside the frame.** Core Image took 8–20 ms whenever the cursor
  changed shape (arrow ↔ text cursor) or moved in a new direction. All 32 directions are
  now built at once on a background queue the first time a shape appears. Until they're
  ready, frames draw plain copies instead of waiting.
- **Reading the system cursor on the main thread.** `NSCursor.currentSystem` is a
  window-server round trip: about 0.5 ms normally, over 10 ms when the Mac is busy. It now
  runs on a background queue, and each frame uses the latest shape available. Screen
  refresh rate and backing scale are cached instead of being queried every frame.
- **Late frames left holes.** The trail covered a fixed time window, so after a late
  frame it no longer reached back to where the previous one ended. It is now the path
  through the last N samples, so consecutive frames always join up. Up to two dropped
  frames are bridged; after a longer stall the trail restarts instead of drawing a
  made-up streak.

**Verified.** Self-tests cover a dropped frame (no gap) and a long stall (no streak).
The timings above come from the installed app.



**Symptom.** On fast moves the trail still looked broken, as if made of separate lines
with gaps in its density, more so the faster the mouse went.

**How it was investigated.** Trails were rendered offscreen for straight lines, circles,
ellipses and figure-8s at increasing speeds (`CURSORBLUR_RENDER_SWEEP=<dir>`), as single
frames, as averages of consecutive frames (roughly what the eye integrates at 120 Hz),
and as pixel-level crops at true Retina resolution.

A first round of fixes changed the fade-in above the threshold and eased *Head bias* at
high speed. In hands-on use it felt worse, and the scaled-down sheets didn't show why.
The pixel-level crops did: the trail was a **comb**. Copies sat 1.5 pt (3 pixels) apart,
and each copy's dark outline drew its own line, so the smear was made of stripes and the
gaps between them. The faster the move, the longer the comb.

**Fix.** Each copy is drawn pre-blurred along the direction of motion by one copy spacing
(a Core Image motion blur, cached per cursor image and per 1 of 32 directions).
Neighbouring copies blend into a continuous gradient at any speed and on any curve. The
spline also uses the two samples before the trail, so even a one-frame trail bends.
The first-round changes were reverted.

| Option | Cost per frame (80 pt trail) | Result |
|---|---|---|
| v0.1.3: copy every 1.5 pt | 1.04 ms | comb |
| copies 3× denser | 3.08 ms | smooth |
| copies 6× denser | 6.22 ms | smooth |
| **pre-blurred copies** | **1.35 ms** | **smooth** |

Measured with `CURSORBLUR_BENCH=1`. The budget at 120 Hz is 8.3 ms per frame.

Also tested and not adopted: opacity per unit length forced to be independent of speed.
Above ~20 pt/frame it is already nearly constant, thanks to the cap on how far opacity
thins out. Below that, forcing it only made the cursor fainter.

![Pixel-level crops, single frame: v0.1.3, 3× and 6× denser copies, pre-blurred copies](trail-pixels.png)

### Fast circles drawn as polygons · v0.1.2, refined in v0.1.3

**Symptom.** Drawing very fast circles, the trail traced a polygon instead of a round
curve.

**Cause.** The pointer was sampled once per display frame and the samples were joined
with straight lines. At 6 turns/s and 120 Hz the cursor covers 18° between two frames.
Each frame's trail was a straight chord, and the eye adds the frames together into a
polygon.

**Fix.** A centripetal Catmull-Rom spline through the samples, which passes through
every sample without loops or overshoot. At the newest end, the tangent comes from
quadratic extrapolation of the previous samples, so the curve bends toward the head
without waiting for a future sample. Copies are placed by arc length along the curve.
No latency is added.

**Verified.** A one-turn long exposure: every frame of one turn, overlaid as the eye
integrates them.

![One-turn long exposure of fast circles, including a one-frame trail: straight segments (left) and spline (right)](fast-circles.png)

### Long trail from the window button while minimizing · v0.1.3

**Symptom.** In v0.1.2, minimizing a window and moving the mouse during the animation
left a long trail from the yellow button to the pointer.

**Cause.** v0.1.2 also fed the spline mouse and trackpad events recorded between
frames. macOS can hold those events back during system animations and deliver them
later in a burst, with stale positions. Those stale points landed inside the trail's
time window and dragged it back to the button. The diagnostic log also showed that event
timestamps don't line up exactly with frame samples, so even accepted events could
bend the curve slightly off course.

**Fix.** Events were dropped. On this hardware they arrived less often than display
frames anyway (30–60/s against 120), and the spline alone already rounds the circles.
The trail is now built only from the per-frame pointer position. Its samples are also
bounded by time, not count, so after any stall it cannot reach back to where the pointer
used to be.

**Verified.** Self-tests (`CURSORBLUR_SELFTEST=1`): a 2-frame trail spans exactly 2
frames, and after a 0.4 s stall the trail doesn't reach back to the old position.
Steady 120 fps on the installed app.

### Muddy trail at slow speeds, broken trail on fast flicks · v0.1.1

**Symptom.** Moving slowly, the cursor turned into a grey smudge. On fast flicks the
trail broke into a comb of separate arrows.

**Cause.** Every frame segment got the same number of copies (11), whatever the
distance travelled. On a 5 pt move 11 copies piled up in a few pixels, so the black
outlines covered the white fill. On a 70 pt flick the same 11 copies were 6 pt apart.

**Fix.**
- Copies are now spaced evenly along the path (the *Density* setting: one every ~1.5 pt
  by default). Fast segments get more copies and slow ones fewer, up to 128 per segment.
- Opacity is shared out across the copies, with a cap on how far it thins so fast flicks
  stay visible.
- Above the movement threshold the trail fades in over 16 pt instead of switching on at
  once, so slow, precise moves keep the cursor sharp.

**Verified.** An offscreen render of the trail at eight speeds, old algorithm against
new:

![Trail at 3–70 pt per frame: fixed copies per frame (left) and adaptive density (right)](trail-density.png)

### Real cursor looked visible again in hide mode · regression, fixed before release

**Symptom.** After the menu redesign, *Hide real cursor* seemed to do nothing.

**Cause.** The real cursor *was* hidden. A refactor had started drawing the replacement
cursor fully opaque at every position, so the head no longer dissolved into its blur and
read as the real pointer with a trail behind it.

**Fix.** While moving, the head is again part of the blur. It is drawn sharp only once
the cursor stops. The menu preview follows the same rule.

**Verified.** Offscreen renders with hide mode on and off.

### Blurry cursor on Retina displays

**Cause.** The cursor image was rasterized at 1× and stretched on 2× screens.

**Fix.** The cursor is rasterized at the display's backing scale.

---

## Performance

### Stutter and lingering trails in the packaged app only

**Symptom.** Built from the terminal it was smooth. As a `.app` launched from Finder it
stuttered, and trails stayed on screen.

**Cause.** App Nap. A menu-bar-only app counts as idle, so macOS throttled its display
link. A process started from Terminal isn't napped, which is why it only happened in the
bundle.

**Fix.** A user-initiated, latency-critical activity, plus `NSAppSleepDisabled` in
Info.plist.

**Verified.** A frame-rate log (`CURSORBLUR_DEBUG=1`) on the installed app: a steady
120 fps while moving and at rest.

### A window-server round trip on every frame

**Cause.** `NSCursor.currentSystem` was called 120 times a second, and each call
returns a new image.

**Fix.** The cursor image is cached and refreshed every 3 frames. In hide mode it
refreshes every frame, because there the drawn cursor is the only one on screen.

---

## Cursor visibility

### Real cursor reappeared after switching apps

**Cause.** macOS resets the cursor's hide count on app switches, Dock and menu
interactions, and similar events. The app re-hid it only after its own menu closed.

**Fix.** Every ~125 ms the app checks whether the system cursor is visible again. If it
is, the app resets its count and hides it once more. The count stays balanced, so Quit,
SIGINT/SIGTERM and app termination always restore the cursor.

**Verified.** The cursor stayed hidden across repeated app switches and came back on
quit.

---

## Menu

### Slider stuck at its minimum

**Symptom.** Dragging a slider all the way left left its knob dark and unresponsive.

**Cause.** An `NSSlider` inside an `NSMenuItem` loses its mouse-up when the drag leaves
the menu, which is what happens when you drag past the left end to reach the minimum.
The slider stays in its pressed state forever.

**Fix.** A custom slider that tracks the drag in its own event loop, so it receives
every event until release, even outside the menu. It also supports scrolling and
VoiceOver.

**Verified.** A synthetic drag past the menu edge. Before the fix the value stuck at 4
and ignored later drags. After it: 24 → 4 → 22 → 4.

### Explaining what each control does, and what it costs

The menu shows a live preview of the current settings, a small diagram for each control
that changes with its value, and the pointer latency each setting adds:

<p align="center"><img src="menu.png" alt="cursorblur menu: live preview, pointer latency, and a diagram and latency caption for each setting" width="316"></p>

Only *Hide real cursor* adds latency: 1–2 frames, ≈ 8–17 ms at 120 Hz. macOS draws the
real cursor on a hardware layer at scan-out, while anything an app draws goes through
the compositor. With the real cursor visible, that delay touches only the trail. It
shows up as a small gap between the cursor and its trail on fast flicks, which is also
why hiding the real cursor is the default.

---

## Tooling

- `CURSORBLUR_DEBUG=1`: logs, once a second, frame rate, late frames, longest gap, and work per frame by stage.
- `CURSORBLUR_SELFTEST=1`: runs the trail-path self-tests and exits.
- `CURSORBLUR_RENDER_MENU=out.png`: renders the menu rows offscreen.
- `CURSORBLUR_RENDER_TRAILS=out.png`: renders the fast-circle long-exposure comparison.
- `CURSORBLUR_RENDER_SWEEP=<dir>`: renders grids of trails (lines, circles, ellipses, figure-8s) across speeds and settings, including pixel-level crops.
- `CURSORBLUR_BENCH=1`: times the trail renderer per frame for each candidate.
- `./build.sh release`: universal binary, Info.plist, signing (ad-hoc or Developer ID),
  optional notarization, zip and checksum.
