# Phone Layout

PhotoCraft's interface was built for desktop screens. On a phone, the **phone layout** rearranges
it so the canvas keeps the screen.

## Turning it on

**Window › Layout**:

- **Automatic (Phone or Tablet)** (the default): the phone layout is used when the screen's
  smallest side is under 600 dp, which is Android's own line between phones and tablets. A phone
  stays a phone when you turn it sideways, and the layout switches on its own when you rotate,
  open a foldable or use split screen.
- **Phone**: always the phone layout (try it on a tablet).
- **Tablet**: never.

## What changes

### Panels slide out

The right-hand panels shrink to a slim **icon rail**: Properties, Navigator, Color & Swatches,
Layers, History and Brushes.

- **Tap an icon** and that panel slides out over the canvas. The canvas doesn't move or shrink.
- **Tap another icon** to switch panels.
- **Tap the same icon again** (or press Esc, or close or collapse the panel from its tab strip)
  to put it away.

### A smaller interface

With **Preferences › Interface › UI Scale** on **Auto**, the interface is drawn at 75% of the
phone's own scale, so more fits on screen. Choose a fixed size there (100%, 125%…) if you prefer;
a fixed size is always used as chosen.

### Dialogs fit the screen

Dialogs (New Document, Image Size, Preferences and the rest) take the screen's width and stay
centred. A dialog taller than the screen scrolls, so **OK**, **Cancel** and **Apply** can always
be reached. In Preferences, the section list becomes a menu at the top and each label sits above
its setting.

### A swipeable top bar

When the options bar (the tool's settings along the top) is wider than the screen, swipe it
sideways to see the rest.

### A slimmer Shortcut Pad

The [Shortcut Pad](Shortcut-Pad) is 56 points wide instead of 72.

## Tips for phones

- Use the [full screen key](Full-Screen) for more room while drawing: its first step keeps the
  tool bar and options bar.
- Set **Window › Touch Input** to **Finger Moves Canvas** if you draw with a pen and want one
  finger to move around.
- Hold a finger still to [right-click](Right-Click).
