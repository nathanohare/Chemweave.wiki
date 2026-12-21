← [Ribbon](Canvas-Ribbon) · [Canvas](Canvas) · [Text and captions](Canvas-Text-and-Captions) →

**On this page**

- [The toolbox](#the-toolbox): [Select and eraser](#select-and-eraser) · [Bonds and chains](#bonds-and-chains) · [Rings](#rings) · [Templates](#templates) · [Text, periodic table and fragmentation](#text-periodic-table-and-fragmentation) · [Arrows, mechanism symbols, shapes and brackets](#arrows-mechanism-symbols-shapes-and-brackets)
- [Keyboard shortcuts on atoms and bonds](#keyboard-shortcuts-on-atoms-and-bonds)

## The toolbox

The drawing tools run down the left side, in groups. A button with a small arrow in its corner holds a set of tools; click the corner, click the button again once it is in use, right-click it, or press and hold it to open the set. The button then shows the tool you used last. Text, arrows and the mechanism symbols sit just under the bonds so they show without scrolling; the toolbox is always two columns wide (one if you choose **One Column Outside Canvas**), in every mode, and on a short window it scrolls inside itself, with a scroll bar. Rest the mouse on any tool to see its name and shortcut key, and watch the status bar at the bottom of the window for how to use it.

### Select and eraser

- **Select and move** (Space): click to select, drag a box around things to select them, drag a selection to move it. Canvas mode starts with this tool, and so does each new or opened drawing; a tab you go back to keeps the tool you were using. Double-click an atom or bond to select its whole structure. Delete removes the selection.
- **Lasso select** (click the Select button again while it is in use, right-click it, or press and hold, then pick the loop): drag a loop around what to select, to pick a few pieces out of a crowded scheme without catching their neighbors. Shift adds to the selection.
- **Eraser**: click an atom, bond, caption, arrow or shape to remove it.

### Bonds and chains


Single, double and triple bonds (a quadruple bond is off the toolbox: find it with Search); wedge, hashed wedge, hashed, bold, dashed and wavy bonds; a partial bond; a dative bond; a hapto (η) bond; and the chain tool.

- Click empty space or an atom to draw a bond; drag to aim it. New bonds point in 15° steps and are a standard length. Hold Alt while drawing to draw at any angle, or turn off **Chemistry ▸ Drawing Aids ▸ Fixed Bond Lengths** (Ctrl+L) and **Fixed Angles** (Ctrl+E). With **Fixed Angles** off, hold Shift to snap to the selected angle increment (a bond drawn on from an alkyne or allene carbon still carries straight on, as below).
- Bonds, rings and chains added to a structure match that structure's own bond length, line widths and colors, so a structure pasted from ChemDraw or drawn in another style stays consistent as you add to it. To always use the document's drawing settings instead, turn off **Edit ▸ Settings ▸ Structure Drawing ▸ New bonds match the structure they're added to**.
- Alkyne, nitrile and allene carbons are drawn linear, as the IUPAC recommendations for structure diagrams (2008) ask: a triple bond drawn off a chain end, a bond drawn on from an alkyne carbon, and an allene's second double bond all carry straight on (a drag within about 35° of straight snaps to it). When you make an existing bond triple (or give a carbon a second double bond), the smaller side swings around so the sp carbon's two bonds line up; rings are left as they are. To leave atoms where they are, turn off **Edit ▸ Settings ▸ Structure Drawing ▸ Straighten alkynes and allenes when a bond becomes triple**.
- Click an existing bond with the single bond tool to step it through single, double and triple. Click a double bond again with the double bond tool to move its second line. Click a wedge or dative bond again to reverse it.
- Draw a dative bond from the donor atom to the acceptor (H3N→BF3). Neither atom loses a hydrogen for it.
- **Partial bond**: a bond forming or breaking in a transition state, drawn dashed (press `P` over any bond to make it one). Like a dative bond it leaves both atoms' hydrogens as they were, it gets no valence warning, and the formula and SMILES leave it out. It saves to CDXML as a half bond (Order 0.5). **Chemistry ▸ Reactions and Schemes ▸ Transition State Brackets ‡** then puts square brackets around the selected transition state with ‡ at the upper right.
- **Hapto (η) bond**: drag from a metal into a ring, or onto a C=C, to bond the metal to its middle (η⁵-Cp, η⁶-arene, η³-allyl, η²-alkene; the η number is how many atoms it holds). Drag the other way, from the ring to empty space, for a new metal M. Click inside a ring or on a bond for a new metal there. The bond stays in the middle when you move or reshape the ring. Click a hapto bond to draw it as a line to each atom instead (some draw ferrocene that way). An η⁵ or η⁶ ring is drawn delocalized, with a circle inside, and an η³-allyl or η⁴-diene (butadiene, a cyclohexadiene) with one arc along its atoms; **Kekulé Form for η Ligand** on the right-click menu (on the η bond, or under **Structure**) draws one with its double bonds again (the choice is saved in CDXML), and **Edit ▸ Settings ▸ Structure Drawing ▸ Draw η³, η⁵ and η⁶ ligands as delocalized** turns the delocalized look off everywhere. Only the style changes: the bonds stay as drawn, so SMILES, formula and files are the same either way. In ChemDraw the bond opens as a multicenter attachment.
- **Chain**: drag from empty space or an atom; a number shows how many bonds you have. Or click and type how many atoms you want. Alt+click draws the same number again.

### Rings

Cyclopropane to cyclooctane, benzene and cyclopentadiene.

- Click empty space to place a ring, a bond to fuse it on, or an atom to make a spiro ring. Alt+click an atom to attach the ring by a new bond instead. Drag to turn it.
- With benzene, Shift+click swaps the double bonds around; Ctrl+click draws it with a circle inside. Ctrl+click with cyclopentadiene also draws a circle.

#### Flat, chair, flipped chair and boat


A cyclohexane (or any six-membered ring of single bonds, such as a tetrahydropyran) can be drawn four ways, and it stays the same molecule in each: every group keeps its face of the ring, so its stereochemistry never changes, and the SMILES, the formula and the R/S labels stay the same.

- Select the ring (or its whole structure) with the pointer over the drawing and press **Tab**: flat, then chair, then the flipped chair, then boat, then flat again. A wedge on the flat ring becomes an axial or equatorial bond on the same face of the chair.
- On a chair with groups on it, **Tab** (or **]**) walks the ring around one place clockwise and **[** walks it back. The picture turns; the conformer doesn't, so axial groups stay axial.
- **Shift+Tab** flips the chair: axial and equatorial swap.
- **\\** goes straight between the flat drawing and the chair, from any shape, keeping the stereochemistry.
- The same commands are on the right-click menu under **Ring Shape**.
- A structure selected with Tab (Select Next Structure) isn't changed: Tab goes on to the next one.
- A ring fused or bridged to another keeps its shape.

A chair or boat drawn without wedges still has its stereochemistry read from its shape, so it keeps it when saved and opened again.

### Templates

Ready-made structures in palettes on the toolbox, plus **My templates**:

- **Ring systems**, **Heterocycles**, **Amino acids** and **Sugars**: Haworth projections of both anomers of glucose, galactose, mannose, GlcNAc and GalNAc, plus glucuronic acid, xylose, L-fucose, L-rhamnose, ribose, 2-deoxyribose, L-arabinose and fructose, and the pyranoses as ⁴C₁ chairs. Each Haworth is checked, stereocenter by stereocenter, against its name.
- **Nucleic acids**: the bases (A, G, C, T, U, joined by a new bond from N9 or N1 when you click a sugar's C1′), the eight ribo- and deoxyribonucleosides, their 5′-monophosphates, ADP and ATP, drawn on Haworth rings.
- **Conformers and fused rings in 3-D**: the cyclohexane chair (both ring flips, bare and with every axial and equatorial bond) and boat; trans- and cis-decalin, trans-hydrindane, cis-hydrindane, perhydrophenanthrene and perhydroanthracene, the 5α and 5β steroid skeletons, adamantane and cubane.
- **Crossing bonds in 3-D drawings**: in anything placed from these palettes (and rings fused onto them), the bond that is further back gets the small white gap where a nearer bond crosses it.
- **Projections and stereocenters**: Newman, sawhorse and Fischer projections; tetrahedral centers drawn several ways; trigonal bipyramidal, octahedral, square pyramidal and square planar centers; zig-zag chains with wedges.
- **Large rings**: 9- to 20-membered rings, as polygons and folded.
- **Aromatics**: from the cyclopropenylium ion to coronene and porphine, plus corannulene, triptycene and C₆₀.
- **Rings in perspective**: 3- to 6-membered rings seen at an angle, with and without bold front bonds.
- **Metal complexes**: coordination geometries around a metal M (linear to octahedral, with wedges for the bonds toward you), η³-allyl and η²-alkene complexes, a chloride-bridged dimer, an M≣M quadruple bond and a β-agostic alkyl.
- **Metallocenes and half-sandwich complexes**: ferrocene staggered and eclipsed, Cp₂M both ways, decamethylferrocene, ferrocenium, cobaltocenium, bis(benzene)chromium and uranocene; a ferrocenyl group (click an atom and it joins it by a bond, kept upright and flipped to face the way the bond goes), 1,1′- and 1,2-disubstituted ferrocenes; bent metallocenes (Cp₂MX₂, Cp₂TiCl₂, Cp₂ZrCl₂, the Schwartz, Petasis and Tebbe reagents, Cp₂TiCl, Cp*₂MX₂); ansa-metallocenes with an SiMe₂ or CH₂CH₂ bridge, rac-(EBI)ZrCl₂ and the constrained-geometry catalyst; piano stools CpML₃, Cp*ML₃, (η⁶-arene)ML₃, CpML₂, (benzene)Cr(CO)₃, CpMn(CO)₃ and Fp–R; and the [Cp*RhCl₂]₂ and [(p-cymene)RuCl₂]₂ dimers. They are built from the real shapes (ring tilts and metal–ring distances from crystal structures) and drawn the textbook way, the rings seen from a little above, with a hapto bond from the metal to each ring's middle, so the Analysis panel's electron count works on them (Cp₂ZrCl₂ is Zr(IV), d⁰, 16 electrons).
- **Ligands**: PPh₃, PCy₃, P(t-Bu)₃, XPhos, SPhos, t-BuXPhos, RuPhos, BrettPhos, dppe, dppp, dppf, BINAP, Xantphos, IMes, IPr, SIMes, SIPr, CO, MeCN, pyridine, bipy, dtbbpy, phen, TMEDA, en, acac, Ph-BOX, Jacobsen's salen, ppy, the t-Bu-PNP pincer, Cp, Cp*, benzene, p-cymene, indenyl, allyl, ethylene and COD. Click a metal and the ligand goes on it, on its most open side; a chelate's donors both bond to it. The palette's first button opens the Ligand Library, with several hundred more.

The conformers are drawn from real 3-D models (MMFF94 geometries), so their bond angles and ring shapes are true to life.

- Click empty space to place a template (drag while placing to turn it).
- Click a bond to fuse it on: pyridine on a benzene bond gives quinoline.
- Click an atom to join it there. Hold Alt to join it the other way (by a new bond, or sharing the atom).

#### Fusing conformers

When you fuse a conformer onto a ring that is itself drawn in 3-D (a chair, envelope, half-chair, decalin and so on), Chemweave calculates the ways the two rings can really share the bond and offers only those. A chair on a chair, for example, can join trans (both new bonds equatorial, as in trans-decalin) or cis (one axial, one equatorial, either way around).

- **Press and hold** on the bond: the blue outline shows the best way (trans first, then cis), with its name beside it ("trans-fused · 1 of 3").
- **Move the pointer** toward where you want the new ring: the outline swaps to the fusion lying nearest the pointer.
- **Tab** and **Shift+Tab**, with the mouse still held, step through the ways one at a time.
- **Release** to place it.
- Or **right-click the bond** and pick **Fuse a Ring Here**: each conformer that fits, and the ways it can join (Trans-fused, Cis-fused 1, Cis-fused 2).
- The `9` and `0` keys on a bond of a chair fuse another chair trans and cis.

This is enough to build decalins, hydrindanes, steroids (5α and 5β), triterpenes such as oleanane, and the hydroazulenes of the guaianes ring by ring.

#### Metal complexes


Metals know they are metals: a metal gets no hydrogens and no valence warning however many ligands it holds, and a phosphine, amine, pyridine, bridging chloride or carbonyl on a metal keeps the hydrogens and charges it had (PPh₃ stays P, not PH; M–C≡O needs no charges). Ligand labels work too: type PPh3, dppe, BINAP, XPhos, bpy, IMes, Cp*, COD, acac, THF and so on as labels on a metal. The formula and masses in the Analysis panel count them all, ferrocene included.

- Right-click a metal: **Add Ligand** puts a ligand from the list on it, or opens the Ligand Library for the rest.
- **Chemistry ▸ Metals ▸ Ligand Library…** (or the first button on the **Ligands** palette): 291 ligands in 17 families, among them monophosphines, Buchwald biaryl phosphines, bis- and chiral bisphosphines (DuPhos, Josiphos, SEGPHOS), phosphoramidites, NHCs and CAACs, pyridines and bipyridines, amines and aza-macrocycles, BOX and PyBOX, salens, porphyrins, pincers, β-diketonates and carboxylates, solvents and crown ethers, and π-ligands. Search by abbreviation (dppf), part of a name (bipyridine), PubChem number, or how it bonds (LX, L2X2), or pick a family on the left. Each ligand is drawn on a metal M the usual way around (the metal on the left of a chelate's donors, macrocycles around it), with groups such as PPh2, PCy2 and P(t-Bu)2 kept as labels. The panel on the right gives its names, how it bonds (L₂, LX, η⁵…), its PubChem record and the SMILES its abbreviation stands for (click it to copy). **Use Template** (or double-click, or Enter) picks its drawing as the tool: click a metal to put it on. The window stays open beside the drawing until you close it.
- For common phosphines and phosphites the Ligand Library also shows the **Cone angle** and **Buried volume**, each with its reference behind the "i".
- Every abbreviation in the Ligand Library also works typed as a label (dppf, dtbbpy, IPr*, Cp′, 18-crown-6, PhPyBOX), inside a longer label too (Pd(dppf)Cl2). Rest the mouse on one to see its drawing on a metal with its name, and **Expand Label** draws it out from that drawing. The electron count knows how each one bonds (Ni(dtbbpy)Cl₂ is Ni(II), 16 electrons; Co(salen) is Co(II), 15).
- **Chemistry ▸ Metals ▸ Add Hapto Bond (η)**: select a metal and the ring or π-bond atoms; their bonds become one hapto bond to the middle. **Split Hapto Bond** goes back to a bond to each atom.
- **Chemistry ▸ Labels and Numbers ▸ Expand Label**: draws a label out as atoms. A ligand on a metal comes from its template (dppe gives both P atoms bonded to the metal); a ligand's name on its own, as a label or a text box (BINAP, dppf, salen), gives the free ligand drawn the usual way around, BINAP with its two PPh2 groups side by side on the left. Groups such as PPh2 stay labels. Other abbreviations (OMe, Boc, CO₂Et) are laid out along the bond they hung from.
- **Chemistry ▸ Labels and Numbers ▸ Expand Label Fully** (also on the right-click menu): the same, drawn out down to every atom. A library ligand uses its own drawing in full, the same way around as its usual one (BINAP with all four phenyls); any labels still left (dppf's PPh2, a PPh2 you typed in a chain) are drawn out where they are, each group turned into the room around its atom. It is one step to undo. In a crowded complex the phenyls can land on the metal's other ligands: move those after.

**Insert ▸ Structure from Sequence…** draws a peptide in full from its sequence: one-letter codes (GLYPHS; lowercase letters are D-amino acids, which can be turned off), or three-letter codes (Boc-Ala-D-Phe-Gly-OMe). Spaces, numbers and a FASTA header line are skipped. Pick the N-terminus (H, Ac, Boc, Fmoc, Cbz, Bz) and C-terminus (acid, amide, OMe, OEt, OtBu, OBn), or write them into a three-letter sequence. The backbone is a zig-zag with the side chains in turn up and down; the chain bends at each proline, whose ring is fused to the backbone.

To make a custom template, select a structure and click the first button on the **My templates** palette, or use **Chemistry ▸ Abbreviations and Templates ▸ Save as Template…**. Give it a name and it appears in the palette. **Chemistry ▸ Abbreviations and Templates ▸ Delete Template…** removes one.

### Text, periodic table and fragmentation

- **Text**: click an atom to type a label, or empty space for a caption. See [Text and captions](Canvas-Text-and-Captions#text-and-captions).
- **Periodic table**: pick an element, then click atoms to change them, or empty space to add a lone atom. Atoms already selected change at once. You can type a symbol in its box and press Enter. Open it from **Chemistry ▸ Look Up ▸ Periodic Table…** or Search.
- **Mass fragmentation**: see [Mass fragmentation](Canvas-Analysis-Panel#mass-fragmentation).
- **Perspective** and **3-D Perspective** (one button, two tools): see [Rotating a structure in perspective](Canvas-Moving-and-Rotating#rotating-a-structure-in-perspective).

### Arrows, mechanism symbols, shapes and brackets


![A Diels–Alder reaction drawn with curved arrows: from each C=C of butadiene and acrolein to where a new bond forms, then the acrolein dragged away and back while the arrows follow it](https://raw.githubusercontent.com/nathanohare/Chemweave/main/docs/images/mechanism.gif)

- **Arrow types:** every arrow is one of three kinds, and the Arrows palette is laid out under those headings.
  - **Reaction**: reaction, dashed, hollow-headed, equilibrium, crossed-out and hashed-out arrows. Chemweave finds each one's starting materials, products and conditions, and plain reaction arrows show the dashed text guides for typing reagents.
  - **Mechanism**: the mechanism arrow (electron pair) and the fishhook arrow (one electron), each also S-shaped. They snap to where electrons come from and go, and **Draw Next Intermediate** draws the next step from them.
  - **Plain**: resonance (heads at both ends), retrosynthetic and dipole arrows. They have no starting materials or products, but Clean Up lines them up with the structures before and after them, and selecting one tints those structures lightly.
  - Change an arrow's type with **Type** in the Style panel or right-click ▸ **Arrow Type** (an arrow drawn as a reaction arrow can be made plain, say, so it is left out of the scheme). A curved arrow can be a mechanism or plain arrow.
- **Arrows**: reaction, dashed, hollow-headed, resonance (heads at both ends), equilibrium, retrosynthetic and crossed-out (reaction does not go). Drag to draw one, or click for a standard length. Drag an end to move it and drag the middle to bend the arrow into an arc. With the arrow tool, Shift+drag from an arrow's end or middle to branch a second arrow off it (one starting material, two products).
- **Mechanism arrows** (electron pair) and **fishhook arrows** (one electron): drag from a lone pair, radical dot, circled charge, atom or bond to an atom or bond, and the arrow snaps into place as in a mechanism. If you have drawn lone pairs on the atom, the arrow starts from the one facing where it goes. A bond's arrow starts from the middle of the bond. Let go between two atoms that are not bonded (the C and C that will join in an aldol or Diels–Alder) and the head points at the new bond's place. The arrow picks the side and curl that keep it clear of the other atoms and bonds, and switches to an S shape when no single bend gets around the structure; swing out to one side as you drag to bend it that way instead. Drag the middle dot to change the curve. Hold Alt to draw freely.
- **Width and height of a curve**: select a curved arrow and drag its middle to bend it more or less as part of a circle, or the diamond on its side to make it wider or narrower. Once it is no longer part of a circle, its top has a diamond too, which changes only its height. The arrow's ends stay where they are. The curve snaps when it is part of a circle; hold Alt to stop that.
- **S-shaped arrows**: the **S-shaped mechanism arrow** and **S-shaped fishhook arrow** tools (under Mechanism in the Arrows palette) always draw two bends, for an arrow that has to go around something or come in from behind. Drag the two diamond handles to shape it. **Chemistry ▸ Mechanism Arrows ▸ Make S-Shaped Arrow** turns a selected curved arrow into an S, and **Chemistry ▸ Mechanism Arrows ▸ Make Single-Curve Arrow** turns it back. **Chemistry ▸ Mechanism Arrows ▸ Flip Arrow Bend** bends a curved arrow the other way around, fishhook and all.
- **Drawing through points:** with a curved arrow tool, click where the arrow starts (a lone pair, atom or bond, or anywhere), click each point it should pass through, then click the atom or bond it points at. Or double-click, or press **Enter**, to end it at the last point. The curve runs smoothly through every point. Press and drag at a point to set the direction the arrow runs through it. **Backspace** takes back the last point and **Esc** stops. The ends stick to the structure and sit at the gap set in Settings, as for a dragged arrow. A double-click on empty space still puts down a curved arrow of the usual size.
- **Drawing freehand:** with a curved arrow tool, hold **Ctrl** (**Cmd** on a Mac) while you drag, or draw with a pen or Apple Pencil, and the arrow follows your stroke. When you let go it becomes a few smooth curves with round join handles you can drag. The ends still snap to the lone pair, atom or bond they start and end on, and stick there.
- **Reshaping by the line:** with a curved arrow tool, drag the line of a selected S-shaped (or longer) arrow and that stretch of the curve follows the pointer; its ends and joins stay put and smooth joins stay smooth. (With the select tool, dragging the line moves the whole arrow.)
- **Longer paths:** any curved arrow can be grown into a longer path with more bends. Double-click a selected curved arrow's line to add a join there (a round handle); the shape doesn't change until you drag it. Drag a join to move that part of the path (its two diamond handles go with it), or drag a diamond handle to bend the curve. At a smooth join the handle across the join turns with the one you drag, so the curve stays smooth; hold **Alt** while dragging to move just the one handle and make a sharp corner. Hold **Shift** to turn a handle in 15° steps around its join, or to slide a join along the line of its handles. Click a handle or join and the arrow keys nudge it (Shift for bigger steps); **Delete** takes out a join that was clicked, and so does double-clicking it. Right-click the arrow for **Add Bend Here**, and right-click a join for **Remove Bend**, **Smooth Join** (handles in line, each keeping its length) and **Symmetric Join** (in line and the same length). These are also in **Chemistry ▸ Mechanism Arrows**. A single-curve arrow becomes the same arc as a path when you add a bend to it.
- **Shapes and path commands:** the Style panel's **Shape** list (and right-click ▸ **Mechanism Arrow ▸ Shape**) gives a selected curved arrow a ready-made shape between the same two ends: **Single curve**, **S**, **U-turn** (out to one side and back in) or **Loop** (curls around on itself). An arrow you have shaped yourself shows as **Own path**. **Reverse Direction** turns an arrow round on the same line so the head is where the tail was (stuck ends swap too). **Smooth Path** turns every sharp corner into a smooth bend, and **Simplify Path** redraws the arrow with as few bends as keep its shape. All are also in **Chemistry ▸ Mechanism Arrows**, next to **Flip Arrow Bend** (a mirror image about the line between the ends).
- **Moving an arrow:** with the select tool, the pointer turns into a hand over an arrow's line: drag there to move the whole arrow. Over a handle it shows what that handle does instead (a bend pointer for an S's diamonds, a two-way pointer for a curve's width and height, the four-way pointer for ends and joins).
- **Gap at the ends:** **Edit ▸ Settings ▸ Structure Drawing** (under **Mechanism arrows**) sets the gap between the tail of an arrow and its origin (an atom or lone pair), and between its head and its target, in points. Leave them blank for the usual gap, which grows with the bond length. New arrows use it, as do arrows stuck to a structure when they are next redrawn; **Clean Up Arrow** redraws selected arrows with it at once. While you point at or type in either box, the preview magnifies that end of the arrow, with the gap marked and its size written.
- **Arrows stay on the structure:** a curved arrow drawn onto a lone pair, atom, bond or new bond's place is stuck there. Move, turn, flip or clean up the structure and the arrow goes with it, stretching if the atoms move apart; undo puts both back. Lone pairs, radical dots and circled charges stay on their atoms the same way. Drag an arrow's end a little and it stays stuck at the new place; drag it right off and it comes loose. **Chemistry ▸ Mechanism Arrows ▸ Detach from Structure** (or **Unstick from structure** in the Style panel) frees a selected arrow, and **Chemistry ▸ Mechanism Arrows ▸ Attach Arrows to Structure** sticks it to whatever its ends are on.
- **Homolysis**: select one or more bonds and choose **Chemistry ▸ Mechanism Arrows ▸ Homolysis Arrows** (or right-click the bond) for the two fishhooks that split each bond, one to each atom, on the open side.
- **Moving an arrow's end:** drag the end of a curved arrow onto a lone pair, atom or bond and it snaps there, keeping the side it bends to. Hold Alt to put the end anywhere.
- **Clean Up Arrow** (**Chemistry ▸ Mechanism Arrows ▸ Clean Up Arrow**, or right-click a curved arrow): redraws the selected curved arrows from the lone pair, bond or atom their tail is on to what their head points at, starting and ending at a sensible angle and clear of the structure. S-shaped arrows stay S-shaped. Undo restores them. It has no key to start with; give it one in **Edit ▸ Keyboard Shortcuts…**. Right-click a curved arrow for the **Mechanism Arrow** menu with all of these.
- **Draw Next Intermediate** (**Chemistry ▸ Mechanism Arrows ▸ Draw Next Intermediate**, or right-click a curved arrow): draws what the curved arrows make, after a reaction arrow, as one undo step. A full head moves a pair of electrons and a fishhook one: from a lone pair (or negative charge or radical) or a bond, to an atom (a new bond to it, or a lone pair on it when the arrow starts on one of its bonds), a bond (made double) or the gap where a new bond forms. An arrow from a double bond moves only its π pair, so the σ bond stays and the bond becomes single. Bonds are made and broken, charges and radicals move, hydrogens stay as they were, and lone pairs, radical dots and circled charges are drawn as the starting structure showed them, counted electron by electron: an atom that gives one electron of a pair (a fishhook) has one pair fewer and a dot, and one electron onto a radical turns its dot into a pair. They go in the open space around the atom, clear of its bonds and of the H and charge of its label. A structure that gains a bond to another is brought alongside and cleaned up; one that comes away is moved off a little. With more than one step drawn, select an arrow or structure of the step you want.
- **Check Arrows** (same menu): checks that the arrows make sense before anything is drawn (Draw Next Intermediate does this too, and draws nothing while there is a problem). Each arrow must start at electrons that are there (an arrow from a carbon with no lone pair is caught, with a hint when it looks drawn the wrong way around), end on an atom, bond or new bond it can reach, and leave no atom past an octet (a five-bond carbon: a nucleophile added to C=O without the π bond moving onto O) and no bond with one electron (a fishhook needs a partner). Choose it again for the next problem; each is selected as it is shown. Aromatic rings drawn with a circle need alternating double bonds for arrows to be read.
- Curved arrows find their own way: a new arrow keeps clear of atoms, labels, bonds and other arrows (where neither a single curve nor an S gets past, it takes a longer way around, through a point or two off to the side), and never puts its head on another arrow's head or under a label. When you move or change a structure so that an arrow stuck to it would run into something, the arrow finds a clear way around again. An arrow you have bent by hand (by its middle handle, which shows a bend pointer) keeps its bend; Clean Up Arrow lets it find its own way again. **Edit ▸ Settings** turns the re-routing off.
- **Files:** S-shaped arrows are saved in .cdxml and .cdx as ChemDraw curves with arrowheads, so ChemDraw shows them. What an arrow is stuck to is saved too, for Chemweave; ChemDraw ignores it.
- **Mechanism symbols**: lone pair, radical dot, circled plus and minus, δ+ and δ−, ‡ (click where it goes), and a single orbital lobe (see [Orbitals](Canvas-Reactions-and-Schemes#orbitals)). Click an atom and the symbol goes in the most open space around it. To put a lone pair (or radical dot or circled charge) somewhere else, press on the atom and drag: the symbol goes aaround the atom after the pointer, and lands where you let go. Hold Alt (or Shift) while dragging to turn it in 15° steps, as when turning a structure. A radical dot makes the atom a radical (one H fewer); a circled charge sets the atom's charge.
- **Moving a charge:** with the selection tool, drag the + or − beside an atom (a carbocation, tropylium's +, or the sign in a label) to wherever you want it. It becomes a sign of its own that stays with its atom, even in the middle of its ring, as ChemDraw's charges do.
- **Charges by labels** sit raised after the label (N⁺). A bond that runs under the sign stops short of it, as in ChemDraw; if that would leave almost nothing of a short bond, the charge moves to a free spot around the label instead.
- **Frames**: rectangles (plain, rounded, with a shadow, dashed), ovals, circles drawn from the center, a filled circle, and plain, dashed and bold lines. Drag to draw; Shift while drawing an oval makes a circle. Drag the corner squares to resize.
- **Brackets**: square, round and curly, transition-state brackets (square, with ‡ at the upper right), and a single left or right bracket. Drag a box to put brackets around it, or click a structure to bracket it.

Select any arrow, shape or bracket to change its line width, color, dashes, fill, corners and shadow in the **Style** panel. When the Style panel floats over the canvas, it hides itself while nothing is selected, rather than sitting there empty, and comes back when you select something or open another of its sections.

## Keyboard shortcuts on atoms and bonds

As in ChemDraw, point at an atom or bond (it highlights blue) and press a key. Some favorites:

- On an atom: `1` adds a bond, `2` a C=O, `6` cyclohexyl, `a` phenyl, `o` makes it O, Shift+O makes it OMe, `+` and `-` charge it.
- On a bond: `2` makes it double, `w` a wedge, `h` a hashed wedge, `a` fuses benzene, `6` fuses cyclohexane, `9` and `0` fuse a chair.

A key that grows something moves the highlight to the new atom, so you can keep typing: `8` then `1` gives an E double bond. Pressing `1` or `0` with the mouse on an atom keeps the highlight there, so `1` three times adds three bonds to it.

[Keyboard and mouse](Keyboard-and-Mouse) has the complete lists. **Edit ▸ Keyboard Shortcuts…** shows every key and lets you change any of them.


← [Ribbon](Canvas-Ribbon) · [Canvas](Canvas) · [Text and captions](Canvas-Text-and-Captions) →

---

<sub>This page is made from [docs/guide/drawing.md](https://github.com/nathanohare/Chemweave/blob/main/docs/guide/drawing.md) in the repository. To change it, edit that file: the wiki is rebuilt from it after each update, which replaces edits made here.</sub>
