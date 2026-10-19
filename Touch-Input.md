# Touch Input

Multi-touch gestures, palm rejection and touch-friendly scrolling. Quick switches are in
**Window › Touch Input**; everything else is in **Window › Touch Input › Touch Input Settings…**.

## On the canvas

| Gesture | Does | Can change |
|---|---|---|
| Two fingers drag | Move (pan) the canvas | On or off |
| Pinch | Zoom around your fingers | On or off |
| Twist two fingers | Rotate the view | On or off |
| Quick two-finger tap | Undo (`Ctrl+Z`) | Any shortcut, a preset or Nothing |
| Quick three-finger tap | Redo (`Ctrl+Shift+Z`) | Any shortcut, a preset or Nothing |
| One finger | Draws and clicks like the pen | Move the canvas, or nothing (gestures only) |

Pinch, twist and pan all work at once, and the picture stays under your fingers.

**What one finger does** (Window › Touch Input):

- **Finger Draws**: a finger paints and clicks like the pen.
- **Finger Moves Canvas**: a finger drags the canvas around; only the pen paints.
- **Finger for Gestures Only**: one finger does nothing on the canvas; only the pen paints.

A lone finger waits a tenth of a second before it starts a stroke, so a second finger landing
with it starts a gesture instead of a stray mark.

## Palm rejection

On by default (**Window › Touch Input › Palm Rejection**). While the pen is touching or hovering
near the screen, fingers and palms are ignored, and a pen touching down drops any fingers already
resting on the screen. Rest your hand while you draw.

Palm rejection relies on the pen being seen: a palm that lands well before the pen comes near
counts as a finger until the pen touches down.

## Menus, panels and lists

- **Swipe** to scroll menus, panels and lists. A flick keeps gliding.
- **Two fingers** scroll anything that scrolls (can be turned off).
- **Brushes, Layers and preset lists**: swiping up or down scrolls the list. To reorder, hold
  the row still for a moment, then drag. A sideways drag moves a slider in a row.
- **The options bar** (the bar along the top with the tool's settings): when it's wider than the
  screen, swipe sideways to see the rest. Hold a control still for a moment, then drag, to work a
  slider or number field.

## Right-click

Hold a finger still on a button, tab, panel or layer for a moment to right-click it. See
[Right-Click](Right-Click).

## Settings

**Window › Touch Input › Touch Input Settings…**:

- **One finger on the canvas**: draw, move the canvas, or nothing.
- **Two fingers on the canvas**: drag to move, pinch to zoom, twist to rotate (each on or off).
- **Taps on the canvas**: the shortcut for the two-finger and three-finger taps.
- **Palm rejection**.
- **Two fingers scroll menus, panels and lists**.
- **Hold a finger still to right-click**.
- **Pen buttons**: see [Pen Support](Pen-Support#pen-buttons).
- **Restore Defaults**.
