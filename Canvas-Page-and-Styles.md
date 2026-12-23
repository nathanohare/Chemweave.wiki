← [Reactions and schemes](Canvas-Reactions-and-Schemes) · [Canvas](Canvas) · [Analysis panel](Canvas-Analysis-Panel) →

**On this page:** [Drawing styles](#drawing-styles) · [Navigating the page](#navigating-the-page) · [The page](#the-page) · [Reading Mode](#reading-mode) · [Colors and palettes](#colors-and-palettes)

## Drawing styles


**File ▸ Drawing Style…** sets how structures are drawn in the tab showing: bond length, line, bold and margin widths, hash spacing, double bond spacing, chain angle, the fonts and sizes of atom labels and captions, the font and size of text above and below reaction arrows (**1 pt smaller** sets it a point under the captions) and of the **Results** line under them, and, under **Reaction arrows**, the arrows' own line width and arrowhead length and width (blank: the bonds' line width, and a head ten line widths long and 2.5 wide). The same section holds how arrows sit in a scheme: how the lines of text above and below the arrow line up and the gap between the arrow and each (the text below follows the text above unless set apart), the Results line's alignment, its gap under the text below and its minimum gap from the arrow (blank: one line of text), whether a numbered list of steps lines up on the left, whether the arrow fits its text, how much arrow shows before and after the text, the gap to the structures and the space either side of +. Leave a distance blank for the value in **Scheme Settings** (the gray number). **ID labels and captions** sets, side by side for ID labels and for linked captions (names, CAS numbers, descriptors and other text linked to a structure), the font and size (blank: the captions'), bold, italic, underline and color, which side of the structure it sits on, how it lines up there (centered, or its left or right edge with the structure's) and the gap (blank: 30% of the bond length). ID labels start bold, everything centered below. Applying a style with **Redraw** gives its look to labels that still have the old one. These go with the style, so a journal style or one of your own carries them, and they are used when you type text by an arrow and by Clean Up Reaction. The preview beside the window is a small reaction laid out by Clean Up Reaction itself, with the arrow fitted to its text, and a close-up of the arrow under it. It redraws as you type. While you point at or type in an arrow distance (line width, arrowhead length or width, or one of the gaps), the close-up magnifies it in a circle, marked as on a technical drawing with its size written. A structure distance (bond length, line width, bold width, margin width, hash spacing or double bond spacing) turns the close-up to that part of the first structure, enlarged, with the distance marked the same way. Every number keeps to a sensible range (a bond length from 4 to 72 pt, a line width from 0.1 to 5 pt, and so on), given in its box's tip.

- **Start from** picks a built-in style: **ACS Document 1996** (every ACS journal), **RSC**, **Nature journals**, **Thieme (Synthesis, Synlett)**, **Wiley (Angewandte, Chemistry Europe)**, **Elsevier (Tetrahedron and others)**, or **Slides (ACS 1996 × 2)**. The line under it says where the numbers come from. Wiley and Elsevier publish only the text size and font, so their bonds are ACS 1996 scaled to 7 pt text; the note under the style says so.
- Every number can be typed over. With **Change widths and font sizes with it** checked, changing the bond length scales the rest in proportion.
- **Save** (beside the name) keeps your settings as one of your custom styles, under that name, in every mode. **Delete** removes one of your own.
- When there are structures already, choose **Redraw the structures already there in the new style** or **Keep their formatting; only new structures use it**.
- Check **Use this style for new canvases** to make every new canvas start in it. If you changed any of its numbers, the changed style is kept in the list under a name of its own, such as **ACS Document 1996 (custom)**, and the style you started from stays as it was. Change that copy again and the copy itself changes, unless another kind of tab starts in it or another open tab is in it: then a further copy is kept.

Press **Apply**. One Undo puts everything back.

## Navigating the page

![Panning a long route with the right and middle mouse buttons, zooming at the pointer with Ctrl+wheel and scrolling sideways with Shift+wheel, with the keys and buttons shown as they are pressed](https://raw.githubusercontent.com/nathanohare/Chemweave/main/docs/images/navigation.gif)

On a big white drawing it is easy to lose your place, especially zoomed in. These help, and each can be switched off in **Edit ▸ Settings ▸ Canvas Page and Navigation** (or from **View ▸ Navigation**):

- **Document Map** (on to start with, but out of the way while the whole drawing fits in the window): a small map of the whole drawing in a corner, with a blue box for the part in the window. Click or drag in it to move there; double-click it to fit the whole drawing. Choose its corner and size, and whether it hides while the whole drawing is on screen.
- **Edge arrows** (on to start with): arrows at the edge of the window point to structures scrolled out of sight, with a count where several lie the same way. Click one to glide to the nearest. They can point to text, arrows and shapes too.
- **Dot grid** (off to start with): faint dots behind the drawing, so you can see it move even with nothing in the window. Fine, normal or wide spacing; the dots spread out as you zoom out.
- **Tint outside the drawing** (off to start with): the empty space beyond everything drawn turns faintly gray, so you can tell at a glance which way the drawing is.
- **Fit** and **Go to Selection**: **F6** fits the whole drawing in the window, and **Shift+F6** brings what is selected into the middle (zoomed out if it is too big). Both are also buttons in the status bar, beside the zoom box.

None of these is saved, printed, copied or exported.

## The page

A drawing is laid out on pages, as in ChemDraw, so you can see how it will print and how it maps onto ChemDraw's pages. A new canvas starts with one page. Draw or move something past it and the next page is added that way; remove it again and the page goes. The page boundaries are a faint dashed line (left out along the top and left fixed edges, where scrolling stops), pages with something on them are white, and empty pages are light gray. Beyond the pages, a fainter outline of more pages shows there is room to keep drawing. Page numbers are not shown on the drawing.

**Fixed edges.** An edge can be fixed so the drawing never grows past it: a fixed edge is a bold line hatched on its outside (like the ground in a physics diagram), and the area beyond it is a darker gray with no pages. Nothing can be drawn, dragged or nudged past it. A new drawing has its top and left edges fixed, as ChemDraw's pages grow right and down. Up to three edges can be fixed, so there is always a way to grow. The fixed edges' line and hatching are hidden unless **Show fixed page edges** is ticked in **Edit ▸ Settings ▸ Canvas Page and Navigation**; either way, scrolling stops a little past a fixed edge, so the page never sits flush against the window. Right-click an empty part of the drawing and use **Page Edges** to fix or free an edge as you go; an edge you fix is fixed where the pages end now.

**Pasting past a fixed edge.** When something you paste would go past a fixed edge, you are asked how to fit it in: **adding pages** moves it inside, as it was pasted, and adds pages the open ways; **wrapping** puts its structures on new rows at the page's edge, like words in a line of text (a reagent over its arrow stays with it). One Undo takes the paste back. **Pasting beyond a fixed edge** in **Edit ▸ Settings ▸ Canvas Page and Navigation** can make either choice the one used every time. A paste is always kept a quarter of an inch in from a fixed edge (less when the room between two fixed edges is only just big enough), so it never sits right against it.

**File ▸ Page Setup…** picks the paper: Letter, A4, Legal, A3, A5, B5, Tabloid, a custom size in inches, or no page (an endless drawing). The page drawn on is half an inch in from each edge of the paper. Choose **Portrait** or **Landscape** (this swaps a custom width and height too), and how the pages work: **Add pages as the drawing grows** (with ticks for the fixed edges), or **Keep it to a set number of pages**, where you give the pages across and down (as in ChemDraw) and can change them whenever you like; nothing can go past its edges, and saving moves anything outside back onto it. Check **Use this for new drawings** to make it the default. The page size and the number of pages are saved in the .cdxml file, so ChemDraw opens it on the same paper and pages (pages added above or to the left of the first are moved to the start when saving, as ChemDraw needs).

**Edit ▸ Settings ▸ Canvas Page and Navigation**, under **Page grid and fixed edges** (also **View ▸ Navigation ▸ Page Grid Settings…**), changes how the pages look: the boundaries dashed, dotted or solid, their thickness, color and strength, how gray empty pages and the space around the pages are, whether the pages beyond are outlined, and the fixed edges: whether they are shown (**Show fixed page edges**, off at first), the line's width, and the hatching's gap, reach, stroke width and slant, and whether it continues around a corner where two fixed edges meet or leans the other way on the side edges so the two meet in a chevron. **View ▸ Navigation ▸ Page Grid** switches the pages off for an endless drawing with nothing fixed. None of this is printed.

**Printing** a drawing on pages prints one sheet for each page, at actual size, as ChemDraw does; check **Skip blank pages**, or choose **The whole drawing on one sheet**.

## Reading Mode


**View ▸ Reading Mode**, or the eye button at the top, shows the page dark: black ink as light gray, white paper as dark gray, and pale fills dimmed. It changes the screen only; saved files, printing, copies and exports stay black on white. **View ▸ Window and Colors ▸ Reading Mode Colors…** picks **Graphite**, **Slate** or **Warm dark**, or custom paper and ink colors.

![The same drawing with Reading Mode on](https://raw.githubusercontent.com/nathanohare/Chemweave/main/docs/images/dark-page.png)

## Colors and palettes

Every color button opens a palette: Automatic, the standard colors, the colors already in the drawing, custom palettes, and **More Colors…**. Atoms, bonds and whole structures can be colored from the Style panel.

**Edit ▸ Color Palettes…** makes rows of your custom colors, which show in every color menu in every mode. Start a **New palette**, add a ready-made row (color-blind safe, grays, blues or warm), or make one from the drawing's colors.


← [Reactions and schemes](Canvas-Reactions-and-Schemes) · [Canvas](Canvas) · [Analysis panel](Canvas-Analysis-Panel) →

---

<sub>This page is made from [docs/guide/drawing.md](https://github.com/nathanohare/Chemweave/blob/main/docs/guide/drawing.md) in the repository. To change it, edit that file: the wiki is rebuilt from it after each update, which replaces edits made here.</sub>
