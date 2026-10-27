# Perspective Ruler

Perspective rulers, like Clip Studio Paint's, for drawing rooms, streets and buildings in
perspective. Strokes snap to the ruler's lines, so freehand lines come out straight and aimed at
the right vanishing point. New in 0.16.0-2.

## Adding a ruler

**View › Perspective Ruler**, then:

| Ruler | Vanishing points | Strokes snap to |
|---|---|---|
| **1-Point Perspective** | One, on the eye level | Lines toward the point, level lines and upright lines |
| **2-Point Perspective** | Two, on the eye level near the sides | Lines toward either point, and upright lines |
| **3-Point Perspective** | The two above plus a third below the canvas | Lines toward any of the three; upright edges lean toward the third |

Picking a ruler replaces the one already there. The ruler draws coloured lines fanning out from
each vanishing point, and the **eye level** (horizon) as a yellow line through the first two.

## Drawing with it

With the Brush, Pencil or Eraser, start a stroke and head roughly where you want it to go. After
a short distance the stroke picks the closest ruler direction and stays on that line until you
lift the pen or finger.

## Snapping on and off

While a document has a ruler, a **ruler button** shows in the options bar, just right of the
symmetry button (on a phone, swipe the options bar to reach it).

- **Highlighted:** strokes snap to the ruler.
- **Not highlighted:** you draw freely, and the ruler's lines dim.

**View › Perspective Ruler › Snap to Perspective** does the same as the button. Holding
**Shift** while you draw doesn't draw freely: it gives Photoshop's straight lines at 45° steps
instead of the ruler's directions.

## Moving vanishing points

Drag a vanishing point's round handle on the canvas. The eye level follows the first two points,
so tilting it tilts the whole scene. Dragging a handle never paints.

## Showing, hiding and clearing

- **View › Perspective Ruler › Show Perspective Ruler** hides or shows the lines.
- **View › Perspective Ruler › Clear Perspective Ruler** removes it.

## Saving and undo

- The ruler is saved with **.pcraft** files and crash-recovery autosaves, so it is there when
  you reopen the document.
- It is **not** kept in PSD files.
- Adding, moving or clearing the ruler can be undone, like guides. Turning snapping or showing
  on and off is not an undo step, and a reopened document starts with the ruler shown and
  snapping on.

## Not available yet

Clip Studio features not in the port yet: fisheye perspective, fixing the eye level in place,
vanishing points at infinity, and adding your own guide lines to a ruler.
