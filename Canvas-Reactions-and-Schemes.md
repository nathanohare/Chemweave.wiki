← [Chemistry menu and warnings](Canvas-Chemistry-Menu) · [Canvas](Canvas) · [Page, styles and colors](Canvas-Page-and-Styles) →

**On this page:** [Tidying and arranging a scheme](#tidying-and-arranging-a-scheme) · [Stoichiometry Table](#stoichiometry-table) · [Check Balance](#check-balance) · [Map Atoms](#map-atoms) · [Lab Calculator](#lab-calculator) · [Number Compounds](#number-compounds) · [Smart Scheme](#smart-scheme) · [Energy diagrams](#energy-diagrams) · [TLC plates and gels](#tlc-plates-and-gels) · [Orbitals](#orbitals) · [MO diagrams](#mo-diagrams) · [Crystal structures](#crystal-structures) · [Transition state brackets and reaction roles](#transition-state-brackets-and-reaction-roles) · [Scheme Settings](#scheme-settings) · [Animating a reaction](#animating-a-reaction) · [Reagents and conditions on an arrow](#reagents-and-conditions-on-an-arrow)

## Reactions and schemes

Most of the commands here are in **Chemistry ▸ Reactions and Schemes**. The clean-up commands are at the top of the **Chemistry** menu, and **Number Compounds…** is under **Chemistry ▸ Labels and Numbers**.

### Tidying and arranging a scheme

![A row of four palladium intermediates turned into a Suzuki–Miyaura catalytic cycle with Arrange Scheme](https://raw.githubusercontent.com/nathanohare/Chemweave/main/docs/images/catalytic-cycle.gif)

- **Clean Up Reaction** (Ctrl+Shift+R): lines up the structures on the arrow, centers the reagents over and under it, and spaces everything evenly. Steps that follow on from one another go on one line, each structure centered on it, and every arrow is made as long as the longest one (the text above and below each stays centered on its arrow). A scheme wrapped onto more rows keeps its rows: each row is tidied on its own line, and later rows start under the first. Press it again immediately on the same steps and each arrow shrinks to fit its own text instead, the structures moving up to keep the spacing even; once more and the arrows match again.
- **Clean Up and Orient Reaction** does the same, first turning each structure so the part it shares with the starting material lies the same way around (see **Match Orientation of First**, next).
- **Match Orientation of First**: select two or more structures. Each is turned so the part it shares with the first one (top left, as a scheme is read) lies the same way around. The shared part is the largest common substructure, with whole rings only. A structure that has to be turned over to match has its wedges and hashes swapped, so its configuration is kept. Structures that share less than a third of their atoms with the first are left alone.
- **Arrange Scheme…**: lays out a multi-step scheme. Click the layouts to try each one: **Line**, **Rows**, **Snake**, **Down the page**, **Catalytic cycle** (select a caption such as the catalyst's name too, and it goes in the middle) and **Branching**. **Done** keeps it; **Cancel** restores it.

### Stoichiometry Table


**Stoichiometry Table…** opens a new spreadsheet with the amounts for a reaction step (select its arrow first when the drawing has more than one): each starting material, reagent and product with its formula and molecular weight. Type the equivalents, the millimoles of the first starting material and, for liquids, the density; the millimoles, masses (mg) and volumes (µL) follow by formulas and change as you type. Text that isn't a compound (a solvent and temperature) is listed as the conditions. Under the table, type the isolated mass of the product to get the **yield**, **E-factor** and **process mass intensity**, all as formulas.

### Check Balance

**Check Balance…** counts each element and the charge on the two sides of a reaction step and says what the products are short of, with a guess at what it is (water, HCl, CO₂, N₂…). Choose whether the reagents over and under the arrow count, or only the starting materials before it.

### Map Atoms


**Map Atoms…** (**Chemistry ▸ Reactions and Schemes**, or right-click a reaction arrow ▸ **Scheme**) numbers each atom of the starting materials and gives the atom it becomes in the products the same number (atom-atom mapping), for the selected step or every step; a product that starts the next step keeps its numbers. Each starting material is laid onto the products along its bonds, element to element, so the fewest bonds are made and broken.

The numbers sit in small rounded boxes beside the atoms: ChemDraw's gray outlines, each number in its own light color, or a custom format, set with **Map Number Format…** (fill color or pattern, outline color and width, number color, bold, rounded corners, shadow) and used for every box. The style is saved with the drawing, so it opens the same on another computer; the last look you chose is the default for new drawings. They save as atom numbers, which ChemDraw shows without the box.

You can also color each atom and its partner the same, and mark bonds made in green and broken in red; atom numbers and highlights you put on yourself are left alone. Where the chemistry allows more than one answer (which oxygen ends up in the water of an esterification), pair the atoms by hand in **Animate Reaction**'s pairing editor and map again. **Copy Reaction as SMILES** and **as RXN** carry the map numbers (`[CH3:1]`), and a mapped reaction SMILES or RXN file pasted in shows its numbers. **Clear Atom Map** takes the map off the selected structures or the whole drawing.

### Lab Calculator

**Lab Calculator…** works out the mass, millimoles and volume of a compound (neat, from its density, or as a solution of known molarity), with purity and equivalents; the mass to weigh out for a solution; and dilutions (c₁V₁ = c₂V₂, leave one box empty). Type in any box and the others follow; each box has its own units. The selected structure's molecular weight is filled in. It is also on the Canvas ribbon (**Home ▸ Look Up** and **Insert ▸ Lab**).

### Number Compounds


![Moving, growing and flipping structures: each compound number stays underneath its structure](https://raw.githubusercontent.com/nathanohare/Chemweave/main/docs/images/id-labels.gif)

**Number Compounds…** puts numbers under the structures in scheme order. Choose 1, 2, 3; 1a, 1b; a, b; A, B; i, ii or I, II; where to start; text before and after (S for S1, S2); bold (the drawing style's ID label bold: changing it here changes it there); whether copies of one structure share a number (**Same structure, same ID**); whether to renumber or keep existing numbers; whether reagents over arrows get numbers; and whether the numbers in each row of a scheme line up on one line (on unless you turn it off). Each number is an ordinary caption you can retype. If two different structures end up with the same number, the Warnings panel says so.

### Smart Scheme


**Smart Scheme…** makes a scheme or catalytic cycle kept as one object. It opens a gallery. The layouts at the top (line, rows, snake, down, tree, cycle) make a scheme of the selected structures, or a blank one to retype when fewer than two are selected (the caret goes straight into its first species, ready to type). **Tree** makes the first structure lead to each of the others.

Below them are eleven ready-made catalytic cycles (Suzuki, Heck, Buchwald–Hartwig, Wilkinson hydrogenation, olefin metathesis, Monsanto, and with two loops: Sonogashira's Pd and Cu cycles, Wacker's Pd and Cu cycles, Ni/Ir metallaphotoredox, neutral and cationic Heck sharing Pd(0), Pd(0)/Pd(II) beside Pd(II)/Pd(IV) C–H arylation), each placed as a Smart Scheme to change into your own; selected structures stand for its first species. Searching the commands for "catalytic cycle" finds it.

**Convert to Smart Scheme** turns a scheme you drew into one, **Ungroup** turns it back into ordinary arrows and text. It is kept in CDXML, PowerPoint, Word and Excel files, and other programs see an ordinary scheme.

#### Changing a Smart Scheme

Selecting it shows a dashed box around each species and **+** buttons between steps (click one to add a species there), and a pane beside it lists the species and each step's conditions: type in it or on the canvas and the other follows. Drag a species in the pane to reorder (or Alt+Up and Alt+Down in its row), **×** to remove it, and pick the layout (line, rows, snake, down, tree, cycle); arrows and conditions follow. In a row, **Enter** goes on to the next species, and at the end of a line or a branch it adds one; **Backspace** in an emptied row takes that species out. The row of the species you are typing in is marked on the page, and a species clicked on the page is marked in the pane. **Delete** with a species selected on the page removes it the same way as **×**: the arrows join up behind it. Retyping a species or its conditions lays a tidy scheme out again so the spacing stays even; a scheme you have nudged by hand is left where it is.

#### Branches in a Smart Scheme

A scheme in a line can **branch**: a side product leading away, a second route or fragment leading in, or a species in equilibrium. Click a species on the page and a **+** appears on each side of it; click one to start a branch there. Or use **+ Add ▸ Branch…** in the pane (or **Add Branch…** on a right-click), which asks which species and whether the branch leads away, leads in or is in equilibrium. The pane then lists the **Main Route** and each **Branch** under its own heading, with **⇄** to reverse the branch, **+** to add a species to it and **×** to take it out; right-click a step for **Reverse Step**. The main route stays the one drawn in the line, however long a branch grows.

A scheme that branches takes three layouts: **Line** (the main route across the page, each branch squarely below or above the species it joins and then alongside), **Down** (the main route down the page, branches beside it) and **Tree** (branches fanned out a column on, on slanted arrows: one species leading to several, or several coming together); Rows, Snake and Cycle are grayed for it. All its arrows are straight, so it opens as an ordinary scheme in other programs. A branching scheme you drew by hand becomes a live one with **Convert to Smart Scheme**, in the layout it is drawn in, and branching Smart Schemes from older files (which could only be retyped) can now be changed and laid out too.

#### Cycles with several loops

A cycle can have any number of loops, and species off it. **+ Add** at the bottom of a cycle's pane adds a **Species**, a **Loop…** or an **Off-Cycle Species…**, starting at the species or step you are typing in; a right-click on the cycle has **Add Loop…** and **Add Off-Cycle Species…** too, starting at what you clicked. A new loop joins the cycle one of four ways: it shares a species (drawn once, between the loops), shares a stretch of two or more species and the steps between them (two pathways with steps in common), turns with a step where the two loops meet like gears (as the Pd and Cu loops of Sonogashira do), or sits beside the cycle. An off-cycle species enters the cycle (a precatalyst), leaves it (deactivation), or is in equilibrium with one of its species (a resting state).

The pane lists each loop under its own heading, with the text in its middle, **+** to add a species to that loop and **×** to take the loop out, and then the off-cycle species. Where another loop is on the far side of a step there is no room for small arrows, so what joins and leaves there is written inside the loop under the step's name, marked + and −. **Step names** switches every step between its short name (OA, TM, RE) and its full one, and **Counterclockwise** turns the cycle the other way. The loops and how they join are read from the arrows themselves, so cycles of two loops from older files open looking as they did and can be changed the same way.

In a cycle, the main arrows run along one smooth loop through every species: drag a species and the arrows on either side reshape so each one leaves it along the same line the one before came in, and the step names and small in and out arrows go with them. **Clean Up** at the bottom of a cycle's pane (also **Clean Up Cycle** on the right-click **Scheme** menu and in the Smart Schemes toolbox) moves the species onto one ellipse that fits where they are, with the arrows along it.

#### The Smart Scheme Species Table

The Smart Scheme Species Table appears by itself beside a Smart Scheme when you select it, so it has no entry under View ▸ Toolboxes. It is compact: the layouts are the small pictures in its title row. Its pin button docks it as a toolbox at the right (or drag its title to any edge of the drawing, or anywhere to leave it floating as a toolbox), where it stays and lists whichever Smart Scheme is selected; the pin again puts it back beside the scheme, and so does closing its toolbox.

The pane's rows show the text as it looks on the page, subscripts and superscripts included; the bar above them works on the row you are typing in: **X₂** subscript (Ctrl+=), **X²** superscript (Ctrl+Shift+=), **Chem** for chemical interpretation (numbers in formulas drop as you type; turn it off to keep the text exactly as typed), **‡ ′ ° •**, **Ω** for Greek letters, arrows and other symbols, and the gear for **Scheme Format**: this scheme's own font, the size of its species typed as text and of its conditions, its arrows (line width, head, head length, shortest arrow) and its spacing (arrow to species, arrow to text). Changes show at once and can be undone; a box left empty follows the drawing style (its value shows grayed in it), and **Use Drawing Style** clears them all. Species and conditions added later take the same look, and the style is kept in the file.

Under each species, the row marked **T** is the text on the arrow to the next one: above and below it, or for a cycle the step's name, what **joins** the cycle there and what **leaves** it. The small hexagon at the end of a joins or leaves box (or, in a scheme, the text above or below an arrow) makes it a structure: a dashed box takes its place on the page, which you draw in or select and paste into, and pressing the hexagon again brings the text back. **Arrows in and out** draws what joins and leaves, text or structures, on small curved arrows into and out of the loop; without it they are written outside the loop. The **i** beside the pane's title sums up how the pane works.

The hexagon button beside a species makes it a structure: a dashed box takes its place in the scheme, which you can draw in (what you draw there becomes the species) or select and paste a structure, SMILES or molfile into with Ctrl+V. Pressing the hexagon again brings the text label back.

### Energy diagrams


**Energy Diagram…** draws a reaction energy diagram from a table: one row per species along the reaction coordinate, and a name and an energy column for each pathway (add pathways to compare routes, each in its own color; leave an energy empty where a pathway has nothing). Choose levels joined by dashed lines or a smooth curve, the axis quantity and unit (ΔG, ΔG°, ΔH, E, ΔE; kcal/mol, kJ/mol, eV), decimal places, the size, whether energies show, the axis, and marking the largest barrier on each pathway (ΔG‡ from the lowest point up to the highest after it). A species two pathways share is drawn once, in black.

Double-click the diagram (or **Edit Energy Diagram…** in the Style panel or right-click menu) to change the numbers; the Style panel also switches the style and the extras immediately. Drag a corner to resize it and it is drawn again to fill the box. Structures you draw on it stay when it is redrawn.

The window's **Structure** column gives each species a structure of its own: click a cell to draw or edit it in a 6 × 4 in drawing box over the page, with the usual tools, as a spreadsheet cell's structure is drawn (**Enlarge** grows the box; Done brings the window back), or use its menu to paste one, look one up by name or SMILES, use the file's geometry or remove it. **Place structures** puts them above each level, below each level, or above peaks and below valleys. The **Position** column places each species along the reaction coordinate: type numbers in any units (only their spacing counts, so 0, 1, 1.5, 3 puts the third species close to the second) and leave a box empty to space that species evenly between its neighbors.

**Format** (under the size) sets the diagram's font, the size of the species names, the energies and the axis titles, the width of the levels, the joining lines and the axes, the axes' color, titles of your own for the side and the bottom, and a background color and border; an empty box follows the drawing style, and **Use Drawing Style** clears them all. The **i** beside the window's title sums up how to fill the table in. The window shows a preview that redraws as you type, and its **‡** button adds a double dagger to the species name you were last in.

**Mark the overall change** adds a double arrow from the first species to the last (ΔG), with a dashed line back to the first. **+ Bracket** adds a double arrow between any two species you pick on a pathway, labeled with the change (ΔG‡ when it climbs to a transition state, a name with ‡, otherwise ΔG); it starts on the pathway's largest climb, and the next one on the first species to the last. Each pathway has a line style beside its color (solid, dashed or dotted) for how its species are joined; a new pathway takes the next color and a line style of its own, and the key shows the styles. ChemDraw has no dotted line, so a dotted line saved to CDXML shows as dashes there and comes back dotted here; PowerPoint keeps the dots.

#### Energy diagrams from Gaussian and ORCA files


**Import Gaussian/ORCA…** reads output files (.log, .out) into the pathway you were last in, one row per file in file-name order (drag a row's ⋮⋮ handle to move it). It reads the free energy when every file has a frequency job, otherwise the electronic energy, relative to the first file and in the unit chosen (changing the unit converts them). A file with one imaginary frequency is a transition state and its name gets a ‡; a number at the start of the file name (1-SM, 2-TS1) only sets the order. The level of theory is read from the route line or input (B3LYP-D3(BJ)/def2-TZVP, SMD(THF)) and written under the diagram, and the last geometry of each file can be drawn over a transition state or under a minimum (**File geometries**: 3-D as balls and sticks, sticks, space-filling spheres or lines, or 2-D structures laid out flat by the chemistry engine, with double and triple bonds calculated from the bond lengths).

**Geometry View…** on a species' Structure menu sets how its own geometry is drawn: its look (any of those, or 2-D for this species alone), the angle it is seen from (drag it around, Shift+drag to turn it in the page, or **Best side**, **↻ 90°** and **⇄ Flip**), which hydrogens show (all, only those on bonds being made or broken, or none), and atoms faded or hidden: pick **Fade**, **Hide** or **Show** and click atoms (check **its whole molecule** to do a whole molecule at once), or **Fade all but the reacting atoms** on a transition state. Hidden atoms stay in the window as ghosts so you can click them back, and the slider sets how pale faded parts are. Check **Use this style and these hydrogens for every species** to match the rest. **Remove Geometry** takes the file's geometry away from that species, so you can draw your own in the Structure column instead (or choose **None** under File geometries to show none at all).

On a transition state the bonds being made and broken are dashed, and **Bond distances on transition states** writes their lengths in Å beside them. The files' free energies, enthalpies and electronic energies are all kept: choose ΔG, ΔH or ΔE on the axis to switch between them.

### TLC plates and gels


**Insert ▸ Lab Figures ▸ TLC Plate…** and **Gel…** draw a TLC plate or a gel from a table you fill in. The lane names and the eluent (a gel's caption) show as they will be drawn, with formulas subscripted as you type; the bar above the table makes the text you are typing bold, italic, underlined, subscript or superscript, as in the Energy Diagram window.

A TLC plate has a row for each spot under its lane's name: type its **Rf**, and pick how it looks from its **Description** menu (intensity faint, normal or strong; size small, normal or large; a spot or a streak; and the stain's color or another). **+ Spot** adds a spot to a lane. A TLC plate takes its colors from the stain you pick (a notebook sketch with circled spots, UV 254 nm, KMnO₄, p-anisaldehyde, CAM, PMA, vanillin, ninhydrin or iodine), and can show the Rf values, the start and solvent-front lines, the lane names and the eluent; **+ Co-spot lane** adds a lane with the spots of the two lanes before it. Drag a spot up or down its lane to change its Rf: it stays in its lane, between the start line (Rf 0) and the solvent front (Rf 1), and the Rf written beside it follows. Check **Lock spots** (in the window or the details panel) so spots can't be dragged; a drag on a locked plate's spot moves the whole plate.

A gel has a row for each lane with its band sizes typed as a list with commas (`3, 1.2 faint`); after a number you can add **faint** or **strong**, **big** or **small**, or a color (blue, pink, yellow…). A gel runs its bands by size on a log scale, as fragments run, with wells at the top; pick the dye (ethidium bromide, SYBR, inverted, Coomassie or silver), add a marker lane from the list (1 kb or 100 bp DNA ladders, a protein marker) or check **Marker** on any lane, and its sizes are written down the left.

Double-click a plate or gel to change it, or drag a corner to resize it and it is drawn again; the Style panel switches the stain and what is written. Everything is ordinary shapes and text, so it opens in ChemDraw too.

### Orbitals

The orbital commands are under **Chemistry ▸ Orbitals**. Select atoms and choose **p Orbitals on Selected Atoms** for a p orbital standing on each one, one lobe shaded, as in a picture of a conjugated π system. **Orbital…** picks the kind (s, p, d, dz², sp, sp², sp³ or a single lobe), how the two phases are shown (one shaded gray, two colors, or outlines only), which way it points (Auto: hybrids point away from the atom's bonds, a single lobe into the most open space, and other orbitals up; or type an angle in degrees, clockwise from straight up), the lobe length and whether to swap the phases. A preview at the top of the window shows the orbital on the first selected atom, with its bonds, as you change the settings. With no atoms selected it goes in the middle of the view. The lobes stay on their atoms and turn with them when the structure moves, turns or flips, and can be restyled like any shape (one undo step).

**Changing an orbital:** double-click an orbital with the selection tool, or right-click it and choose **Edit Orbital…** (also **Chemistry ▸ Orbitals ▸ Edit Orbital…**), for the same window with its settings filled in; **Apply** draws it again on the same atom. Select one and the **Style** panel shows its type, phases, angle, lobe length and Swap phases above its outline and fill, applied as you change them. With several selected, only what you change is applied to each, so each keeps its own angle and size. Turning an orbital by hand is kept: its angle is read from the drawing. Orbitals keep these settings in .cdxml files and in Word, PowerPoint and Excel files; other programs see plain shapes.

**Single lobe** (the last button in the mechanism symbols): click an atom to put one lobe there, its point on the atom, in the most open space around it; press on the atom and drag around it to aim it (Alt for 15° steps). It uses the phases and lobe length last selected in the Orbital window, and stays on its atom like the lobes above.

### MO diagrams


**Chemistry ▸ Orbitals ▸ MO Diagram…** draws a molecular orbital diagram from a table. Start from H₂, N₂, O₂, CO, the π orbitals of ethylene or a blank diagram, then change the table: a row for each energy level with its column (left atom, molecule, right atom), name, energy, number of orbitals and electrons, and for a molecular orbital the atomic orbitals it comes from, which are joined to it with dashed lines. Electrons are filled in by Hund's rule (one in each orbital of a level, then pairs). Energies only set the order and spacing. Names take `_` and `^` for sub- and superscripts (`σ*_{2p}`). Titles go under each column, and an energy arrow up the side is optional. Double-click the diagram to change it, or drag a corner to resize it.

### Crystal structures


Choose **Insert ▸ Lab Figures ▸ Crystal Structure (CIF)…**, or drop a .cif file on the page. Open the CIF file from your X-ray structure and it is shown as thermal ellipsoids (ORTEP, at 30, 50, 70 or 90% probability, with or without principal ellipses) or ball-and-stick. The molecule is completed by the crystal's symmetry, so one sitting on an inversion center is drawn whole.

Drag to rotate it, Shift+drag (or the right button) to rotate it in the plane of the page, use the wheel to magnify, and drag a label to move it; **Best** looks along its thinnest direction, and **Along a/b/c** down a cell axis. Hydrogen atoms, color and labels can be switched off, and the **Shown** list hides a molecule or a disorder part. The **Crystal data** tab lists the formula, cell, space group, R factors and the rest, and **Copy Table** copies it for Word or Excel. **Place on Page** draws it as ovals, lines and text; double-click it to turn it again or change how it is drawn. The viewer is the one from Chem SI Assistant.

### Transition state brackets and reaction roles


- **Transition State Brackets ‡**: square brackets around the selection with ‡ at the upper right.
- **Show Reaction Roles**: marks how Chemweave reads the scheme (starting materials, products, above and below the arrow). A scheme that wraps onto a second row is read as one: the first arrow of a row goes on from the last product of the row above, and it is saved to CDXML as one scheme.
- **How starting materials and products are found:** a structure counts only when it sits in line with the arrow, within about a bond length either side of the line the arrow points along, and within about three bond lengths past the head (or before the tail). More structures joined by + signs carry on from there. When two structures are about as near as each other and neither touches the arrow, Chemweave doesn't guess: neither is taken, and you can set them by hand (Style panel ▸ **Set Selection As**). A starting material or product remembered from a file or an earlier Clean Up is dropped when you move it out of line with the arrow, unless you set it by hand. A row of a wrapped scheme goes on from the row above only when nothing is before its first arrow and the product it goes on from ends the row directly above.

### Scheme Settings

**Scheme Settings…** holds your defaults for schemes, kept between sessions. A drawing style can set its own gaps, alignment and fitting (**Drawing Style ▸ Reaction arrows**), and those win. Distances are in points; leave one blank to scale it with the bond length (the gray number shows what that comes to). Each stays in a sensible range (from 0 up to 30 pt for the text gaps and the space either side of +, and 50 pt for the others): a number typed outside it is brought back to the nearest end, and the box's tip gives the range. While you point at or type in a distance, the preview shows it magnified in a circle beside the scheme, marked as on a technical drawing with its size written.

- **Gap between arrow and structures** and **Space either side of +**, used by Clean Up Reaction and Arrange Scheme.
- **Show text guides on reaction arrows**.
- **Text alignment above the arrow** (left, center or right) and **Gap between arrow and text above** for reagents and conditions; **Text alignment below the arrow** and **Gap between arrow and text below** set the text under it apart (blank or **Same as above** follows the text above).
- **Results alignment** and **Gap between text below and Results**: the Results line (yield, ee, dr) under the text below the arrow.
- **Left-align a numbered list of steps** (on by default): text such as "1. n-BuLi, THF" over "2. PhCHO" lines up on the left whatever the alignment above.
- **Fit arrow length to its text**: the arrow grows or shrinks to its text, and the products, their + signs and their numbers move with the head. **Arrow before the text starts** and **Space between text and arrowhead** set how much arrow shows on each side of the text. Clear it to keep arrows the length you drew them, with the text centered on them.
- **Clean Up Reaction makes arrows the same length** (on by default): clear it to let each arrow keep its own length.
- **Starting materials and products: up to this far past the arrow** and **up to this far off its line**, in bond lengths (3 and 1 when blank): how near a structure must be to an arrow to count as its starting material or product.

### Animating a reaction


![A decalone turned in 3-D into its chair conformation, then its ketone taken on to an imine and an amine, and back again; made with Save GIF](https://raw.githubusercontent.com/nathanohare/Chemweave/main/docs/images/reaction-animation.gif)

**Chemistry ▸ Animate ▸ Animate Reaction…** turns each structure of the scheme into the next as a short animation: atoms move to where they are in the product, bonds that break fade out and bonds that form fade in. It follows the arrows from the first step to the last; with structures selected it keeps to those, and with no arrows it takes the structures from left to right. Right-click a reaction arrow (or pick it and use **Chemistry ▸ Animate ▸ Animate This Step…**) to animate just that step. Starting materials written side by side without a + sign (an enol and the ketone it attacks, with curved arrows between them) are all taken as starting materials, left to right. The animation is based on [cdxmorph](https://github.com/rshenvi/cdxmorph) by Ryan Shenvi (Shenvi Lab), used with permission.

- **Style** (under **Animation**) picks how it plays. **Morph Structures** moves each structure into the next. **Whole Scheme** keeps every structure, arrow and condition where it is drawn and shows each step in turn: the bonds it breaks turn red and fade, and the bonds it forms turn green, then everything settles back to the scheme as drawn. Electrons are counted the way curved arrows count them: an arrow moves one pair, from a lone pair, a σ bond or a π bond. So when a double bond becomes a single bond (C=C to C–C), only its second line, the π bond, turns red and fades: its σ bond is still there and stays black. In the same way only the new line of a bond that gains one (C–O to C=O⁺) turns green, and a whole bond is colored only when the bond itself goes or comes. **Colors** sets the **Breaking** and **Forming** colors (red and green unless you choose others). The pairing decides which bonds those are, so **Edit Pairing…** changes them too, and the step list names the π bonds each step loses and gains. Saving and **Put on Slide** use the chosen style.
- The window shows a preview with **Play**, a slider to step through the frames, and the timing: seconds of movement, frames per second, how long it holds on the first and last structures and pauses on the ones in between, smooth or steady movement, and **Play back to the start** for a loop that never jumps. These are remembered.
- **Steps** lists what each step does: how many atoms are paired and which bonds break and form, numbered as ChemDraw numbers the atoms.
- **Edit Pairing…** shows the starting structure beside the product. Click an atom on the left, then the atom it becomes on the right; click a paired atom on the left again to unpair it. Red bonds break, green bonds form, and orange numbers are atoms with no partner. Your pairs are kept and the rest is matched automatically, unless you check **Use only my pairs**. **Group shifts** (a methyl that moves to the next carbon, typed as `14-17>21`: bond 14–17 keeps its 14 end and swings its 17 end onto 21) and **Moving double bonds** (an enol becoming a ketone, typed as `7-8>4-7`: the 7=8 double bond moves onto 4–7) are typed in the starting structure's numbers. **Save Pairing** keeps it with the arrow, so it is saved in the .cdxml file.
- **Save MP4…** writes a video at the width you set, using the computer's own H.264 encoder (Windows and macOS have one; if yours doesn't, the window says so and you can save a GIF instead). MP4s are smaller and sharper than GIFs and keep the exact frame rate.
- **Save GIF…** writes an animated GIF at the width you set; **Save PNG Frames…** writes every frame as a PNG, in one zip. GIFs store frame times in hundredths of a second, so 24 frames per second plays at 25.
- In Presentation mode, **Put on Slide** places the animation on the current slide as a video (or a GIF where there is no video encoder). It plays on its own, looping, in the slide show and in PowerPoint, and its picture shows the first frame while you edit.
- **Import Pairing…** and **Export Pairing…** read and write cdxmorph's `.mapping.json` files, so a pairing made in either program works in the other.

#### Rotating a structure in 3-D

Put an equivalency sign (two short level lines, =) between two drawings of the same molecule in different orientations, and the animation turns the first into the second in 3-D instead of sliding the atoms flat. The 3-D comes from a structure with 3-D coordinates (for example a .cdxml whose atoms carry `xyz`, as Chem3D writes) placed just above each drawing; without them the step is animated as a flat move. The two 3-D structures are paired by ChemDraw atom numbers when they have them, otherwise by their order, and fitted so the turn is a single rotation. **Steps** shows a turn as "(turn)" with its angle and axis, and warns when the two are mirror images, which no turn can join. Turns and reaction arrows can be mixed in one clip: a scheme like A = A′ → B turns A, then reacts.

### Reagents and conditions on an arrow

![Typing reagents above and conditions below a new reaction arrow: the arrow lengthens to fit the text and the product moves along](https://raw.githubusercontent.com/nathanohare/Chemweave/main/docs/images/smart-arrows.gif)

When you draw a level reaction arrow, dashed text guides with a **+** appear above and below it for a few seconds. Click one and type the reagents or conditions; formulas such as K2CO3 get their subscripts as you type. When you finish, the text is lined up and (with fitting on) the arrow is sized to it. Afterwards, move the mouse just above or below an arrow that has no text on that side and the guide comes back. Once there is text below the arrow, a third guide under it takes the **Results** line: the yield, ee or dr, for when you write them under the arrow rather than under the product. It has its own font, size, alignment and gap (**Drawing Style ▸ Reaction arrows**), keeps its place under the text below through Clean Up Reaction, and is saved as ordinary text below the arrow, so ChemDraw shows it where it is.

Only plain reaction arrows (the **Reaction arrow** tool's) show text guides, so dashed, hollow, equilibrium, crossed-out, retrosynthetic, resonance and dipole arrows don't clutter the page with them. To use them on any other straight arrow, select it and check **Show text guides** in the Style panel, or right-click it and choose **Show Text Guides**; clear it on a reaction arrow to hide its guides.

With an arrow selected, the **Reaction** section of the Style panel also has **Above arrow**, **Below arrow** and **Results** boxes. Type and press Enter to set the text (Shift+Enter starts a new line); empty a box to remove that text. The three buttons beside each box set how that text lines up (left, center or right) for this arrow alone; click the highlighted one again to go back to the drawing style's alignment. A numbered list of steps ("1. n-BuLi, THF" over "2. PhCHO") lines up on the left by itself unless you pick an alignment. Right-click the arrow and choose **Split Steps onto Lines** to put steps written on one line ("1. n-BuLi; 2. PhCHO") onto lines of their own. You can still click any reagent text to edit it by hand, drag it anywhere, and change its font, size or alignment like any caption.


← [Chemistry menu and warnings](Canvas-Chemistry-Menu) · [Canvas](Canvas) · [Page, styles and colors](Canvas-Page-and-Styles) →

---

<sub>This page is made from [docs/guide/drawing.md](https://github.com/nathanohare/Chemweave/blob/main/docs/guide/drawing.md) in the repository. To change it, edit that file: the wiki is rebuilt from it after each update, which replaces edits made here.</sub>
