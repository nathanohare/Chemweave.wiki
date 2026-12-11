← [Text and captions](Canvas-Text-and-Captions) · [Canvas](Canvas) · [Chemistry menu and warnings](Canvas-Chemistry-Menu) →

**On this page**

- [Rotating a structure in perspective](#rotating-a-structure-in-perspective): [Depth shading](#depth-shading)
- [Moving, rotating and the Format menu](#moving-rotating-and-the-format-menu): [Focal points](#focal-points)

## Rotating a structure in perspective

Two tools turn a structure in 3-D as you drag it. Press on a structure (or on the selection, to turn everything selected together) and drag: across turns it about the up–down axis, up or down about the left–right axis, and the near side follows the pointer. Hold **Shift** to turn one way only, in 15° steps. Dragging on empty space draws a selection box. Each drag is one undoable step.

- **Perspective** turns the drawing as a flat sheet, the way ChemDraw does: the structure is foreshortened as it tips, and once you turn it past edge-on (seeing it from behind) its wedges and hashed wedges swap so every stereocenter keeps its R or S. A structure that already has depth (a conformer template, or one turned before) turns with that depth.
- **3-D Perspective** turns the structure's **real shape**. The first time, it builds the shape from your drawing (OpenChemLib conformers, the chosen one relaxed with MMFF94s+), which takes a second or a few for a large molecule; the status bar says "Building the 3-D shape…" and the turn starts as soon as it is ready. A molecule that isn't flat, such as BINAP with its two naphthalenes at right angles, then shows its true shape from every side, where the flat tool would treat it as a flat picture.
  - Which shape is meant comes from the drawing. Every stereocenter drawn with a wedge keeps its configuration. Other wedges, **bold bonds** (nearer you) and **hashed bonds** (further away) pick between shapes the bonds alone can't tell apart, such as a biaryl's two twists: bold one ring of a naphthalene and that ring is the one turned toward you.
  - While you turn, wedges move to whichever bond shows each stereocenter best from that angle, and where two bonds cross the one further back gets a small gap. If from some angle a stereocenter can't be drawn so it reads right (a bond points straight at you), the status bar says so, and letting go there puts the structure back at the last angle that worked.
  - The structure stays live in 3-D: drag it again and it turns on from where it is. Once you change an atom or bond of it, the next turn builds the shape again from the drawing as it is then.
  - If no 3-D shape can be built (R groups, labels that can't be read), or none matches the drawing (the bold bonds and wedges contradict each other), the structure is turned flat instead and a message says why.

**Format ▸ Rotate and Flip ▸ 3-D Rotation…** (and **Perspective** on a structure's right-click menu) turns the selected structures by angles you type: about X (left–right; positive tips the top toward you), then Y (up–down; positive brings the left side toward you), then Z (in the page, clockwise), as the real 3-D shape or as a flat sheet. **Flatten** makes turned structures ordinary flat drawings again: they keep how they look but forget their depth.

A turned structure keeps its 3-D positions in the CDXML file (ChemDraw's `xyz`), as **Place on Page** in the [3-D model](Canvas-Chemistry-Menu#3-d-model) window does.

### Depth shading

**Format ▸ Rotate and Flip ▸ Depth Shading** (also under **Perspective** on a structure's right-click menu) shades every structure drawn in 3-D by depth: the atoms and bonds nearest you are black, fading to gray the further back they lie. That covers structures turned with the Perspective tools, placed from the 3-D Model window, and drawn from the conformer templates. Each structure is shaded over its own depth, front to back; flat drawings are left as they are, and anything you have colored yourself keeps its color. **Depth Shading Settings…** sets the nearest and furthest colors (black and 60% gray, #999999, to start with), whether the fade is even or eased (slow at the front and back, quicker in the middle), and whether lines also thin with depth, and to what width at the back. It is a setting of the app, like the ends of bond lines: pictures you copy or export, and prints, keep the shading, but a CDXML file saves the structure's usual colors. The 3-D Model window has a **Depth** box that fades the back of its model in the same way.

## Moving, rotating and the Format menu

Select something and:

- drag it to move it (with any tool: the pointer turns into a hand over a selection);
- drag the round handle above the selection to turn it;
- use the arrow keys to nudge it 1 pt, or Shift+arrow for 10 pt;
- press Alt+← or Alt+→ to turn it 1°, Alt+↑ or Alt+↓ for 15°.

The **Format** menu has:

- **Align Left**, **Align Center**, **Align Right**, **Align Top**, **Align Middle**, **Align Bottom**. On the ribbon, the **▾** on Align Center or Align Middle chooses what they line up: **Automatic (Focal Points When Set)** (the default: focal points when any selected structure has one, including one the Largest ring preference gives it, otherwise the box centers, as in PowerPoint), **Box Centers** (always the middles of the boxes, on the middle of everything) or **Focal Points** (always focal points, the box center for anything without one). The choice is remembered. **Format ▸ Align** and the right-click **Align** menu also list **Align Center: Box Centers**, **Align Center: Focal Points**, **Align Middle: Box Centers** and **Align Middle: Focal Points**, which use that choice whatever the buttons are set to, and each can have its own shortcut;
- **Distribute Horizontally** and **Distribute Vertically** (three or more things). The **▾** on either button chooses what they make equal: **Automatic (Focal Points When Set)** (the default: the focal points equally far apart when any selected structure has a focal point you set on it, otherwise the gaps; the Largest ring preference alone doesn't count, and a box drawn round the rest stays where it is), **Equal Gaps** (the space between the outlines, as in PowerPoint, always) or **Equal Focal Point Spacing** (the structures' focal points equally far apart, always). The choice is remembered. The right-click **Align** menu lists all four, and each can have its own shortcut;
- **Arrange in a Row**, **Arrange in a Column** and **Arrange in a Grid…** (two or more things): sets them out in reading order (left to right, then down) with the same space between each, each centered in its place. **Arrange in a Grid…** opens a small window that says how many items are selected, with **Rows** and **Columns** (they stay in step: 10 items in 3 columns need 4 rows; it starts as near square as can be), **Row spacing** and **Column spacing**, and a live preview beside them. Compound numbers under structures move with them, selected or not. Structures that share a ring (a set of pyridines, say) line up on that ring rather than on their outlines, so a substituent sticking up doesn't knock one out of line. Structures with [focal points](Canvas-Moving-and-Rotating#focal-points) line up on those instead;
- **Flip Horizontal (Left-Right)** (Ctrl+Shift+H), **Flip Vertical (Top-Bottom)** (Ctrl+Shift+V). A flip makes the mirror image: wedged stereocenters turn over (S becomes R). When that happens a note says so, with an **Undo** button;
- **Flip Horizontal, Preserve Stereochemistry** and **Flip Vertical, Preserve Stereochemistry**: the structure is turned over and its wedges and hashes swap, so every stereocenter keeps its R or S;
- **Rotate Right 90°**, **Rotate Left 90°**, **Rotate 180°** and **Rotate…** (Ctrl+R, any angle);
- **Scale…** (Ctrl+K): by a percentage, or to a bond length in points;
- **Join** (Ctrl+J): joins two selected atoms, or two selected bonds, into one. You can also drag an atom onto another one: it snaps on, the atom it will join lights up, and the two become one when you let go. Drag a chain's end onto its start to close a ring. Hold Alt to drop it without joining;
- **Group** (Ctrl+G) and **Ungroup** (Ctrl+Shift+G): grouped structures, text, arrows and shapes select and move as one. Clicking any part selects the whole group, and a gray dashed box shows it; **Edit ▸ Settings** can make a click pick just the one thing instead. Groups are kept in CDXML files, so ChemDraw opens them as groups too;
- **Bring to Front**, **Bring Forward**, **Send Backward** and **Send to Back** (**Format ▸ Order**, the ribbon's **Arrange** tab and the right-click menu) work on every object, as in PowerPoint: whole structures, text, arrows, shapes and pictures can go in front of or behind one another. Until you reorder something, shapes sit behind structures and text sits on top. A structure's ring fills stay just behind it and its lone pairs on it. The order is saved in CDXML as ChemDraw's drawing order. They also work on selected bonds: where two bonds cross, the one behind gets a small gap. Select an axial bond in a chair and choose Send to Back, for example, and the ring bond it crosses is drawn whole in front of it.

### Focal points

A structure's **focal point** is the spot that counts as its middle when lining things up. Out of the box it is the middle of the structure's box, so a set of pyridines with different groups lines up by their outlines, and the rings end up at different heights. Put the focal point on the ring and they line up on the ring instead.

- **Set it**: right-click inside a ring and choose **Set Ring as Focal Point** (on an atom, **Set Atom as Focal Point**; on a bond, **Set Bond as Focal Point**). Or select one atom, one bond or a whole ring and click **Home ▸ Focal Point ▸ Set as Focal Point**. With nothing suitable selected, that button waits for you to click an atom, a bond or inside a ring on the drawing (Esc cancels). The Style panel's **Focal point** row shows what it is on (Atom, Bond, Ring or Center of box), with **Click an atom, bond or ring…** to click the spot.
- **Give a whole series the same one**: set it on one structure, select it with the others and click **Match Focal Points**. Each structure gets the focal point on the same atom, bond or ring of the part it shares with the first.
- **Reset Focal Point** goes back to the middle of the box.
- **What uses it**: Align Center and Align Middle (on Automatic or Focal Points), Distribute (on Automatic or Equal Focal Point Spacing), Arrange in a Row, Column or Grid, Clean Up's rows and grids, Clean Up Reaction and Smart Scheme rows (the focal point goes on the arrow's line), and turning or flipping one structure (it turns about its focal point). A frame that fits round a structure goes by that structure's focal point when you set one there. Smart guides line focal points up with each other while you drag. Align Left, Right, Top and Bottom still go by the edges.
- **Seeing it**: a selected structure shows its focal point faintly. **Show Focal Points** (Home ▸ Focal Point, or View ▸ Show) marks every structure's. Pointing at Align Center or Middle, Distribute, or Arrange in a Row or Column shows where each structure would go, with a dashed line through the points they line up on; moving off the button clears it. The marks show on screen only: never printed, exported or copied as a picture.
- The focal point moves, turns and flips with its structure, is copied and pasted with it, and is kept in CDXML files (as a hidden tag ChemDraw passes over) and in Word, PowerPoint and Excel files. Deleting the atom, bond or ring it is on goes back to the middle of the box, with a note in the status bar. When two structures with focal points are joined, the one you drew from keeps its own.
- **Presentation and Design** work the same way on structures on a slide or page: Align, Distribute (the Align Center, Align Middle and Distribute buttons on their Home ▸ Arrange group have the same **▾**), Arrange, the hover preview, the right-click commands and the Style panel row. **Format ▸ Align** lists the focal point commands in every mode, with Distribute by Equal Gaps and by Equal Focal Point Spacing (the plain Distribute buttons follow the **▾** choice, Automatic by default).
- **Edit ▸ Settings ▸ Structure Drawing** (under **Groups, linked text and focal points**) picks the mark (Target, Diamond, Crosshair or Center of mass) and where a structure without its own centers: the middle of the structure, or the middle of its largest ring.

**View ▸ Toolboxes ▸ Toolbox: Guides** puts your own guides on the drawing, in blue, with ruler ticks along them: a **crosshair** (dragged by its middle), a line **across**, a line **up and down**, or a **grid** of lines every major tick over the whole drawing. Set the **Major** and **Minor** tick spacing (1" and 0.25" to start). Each box shows its unit, and you can type any unit: 1" or 1 in, 2.5 cm, 30 mm or 12 pt (a bare number is in the rulers' unit). **Snap to Objects** (a check box) turns snapping onto the guides on or off, and **Snap** picks what the guides snap to: major ticks, minor ticks, or both. The **i** beside the toolbox's title has the tip on moving guides. **Style** picks their color (blue to start, or teal, magenta, red, green, orange, gray, or any color from the last box) and **Transparency** fades them, from 0% to 90%, so they stay out of the way of the drawing. With snapping on, the atom or bond end you grab, or a caption's corner, snaps onto a guide and slides along it from tick to tick. Drag a guide with the Select tool, and drop it off the drawing to remove it. Each canvas has its own guides. Guides are saved in CDXML files (ChemDraw passes over them) but never show in pictures, exports or prints. Hold Alt while dragging to move freely.

Undo (Ctrl+Z) and Redo (Ctrl+Y) select what they changed, so you can see what came back and move it immediately.

To start a reaction quickly, select a structure and press Ctrl+→ (or Ctrl+←, Ctrl+↑, Ctrl+↓): you get a reaction arrow and a copy of the structure to edit into the product.


← [Text and captions](Canvas-Text-and-Captions) · [Canvas](Canvas) · [Chemistry menu and warnings](Canvas-Chemistry-Menu) →

---

<sub>This page is made from [docs/guide/drawing.md](https://github.com/nathanohare/Chemweave/blob/main/docs/guide/drawing.md) in the repository. To change it, edit that file: the wiki is rebuilt from it after each update, which replaces edits made here.</sub>
