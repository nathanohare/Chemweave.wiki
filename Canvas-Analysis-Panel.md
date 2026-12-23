← [Page, styles and colors](Canvas-Page-and-Styles) · [Canvas](Canvas) · [Pictures, hand drawings and references](Canvas-Pictures-and-References) →

**On this page**

- [The Analysis panel](#the-analysis-panel): [Electron Count in the Side Panel](#electron-count-in-the-side-panel) · [Choosing what the panel shows](#choosing-what-the-panel-shows) · [Predicted NMR](#predicted-nmr)
- [Mass fragmentation](#mass-fragmentation)

## The Analysis panel


Select a structure and the **Analysis** panel shows the list below. In the Canvas it drops down from the **Analysis** box at the right end of the ribbon (see [The Canvas ribbon](Canvas-Ribbon#the-canvas-ribbon)); in the other modes it is in the side panel on the right.

- its formula, with its systematic name after it (see [Structure to Name](Canvas-Chemistry-Menu#structure-to-name)). The namer starts automatically a few seconds after the first structure is analyzed;
- exact mass and molecular weight;
- the m/z of the ion selected in the list on its own row ([M+H]⁺, [M+Na]⁺, [M−H]⁻ and so on), with an **HRMS text** button at the end of the row;
- elemental analysis (percentages), with an **Anal. text** button at the end of the row;
- bench values: density, boiling and melting points, and (when turned on) vapor pressure at 25 °C, flash point and refractive index. Once the structure has been looked up on PubChem these are the measured values (marked **PubChem**); before that they are estimates (marked *est.*): density by Girolami's method (J. Chem. Educ. 1994, 71, 962, typically within 0.05 g/mL), boiling and melting points by Joback's method, and vapor pressure from the boiling point. A boiling point PubChem gives only under vacuum is converted to 1 atm and shown in italics as an estimate; its tooltip gives the measured temperature and pressure;
- any of the properties as a row of its own (cLogP, tPSA, H-bond donors and acceptors, logS, pKa and so on), when you turn it on;
- lab calculations: one is there to start with, the mass and volume of 0.5 mmol of the selection (see below);
- **Isotope pattern**: the peaks of that ion, drawn and listed (useful for Cl, Br and metals such as Pd, Ru, Ir and Pt). Every element with a stable isotope is known, so only Tc, Pm and the radioactive heavy elements give no pattern;
- **Electron count**, for a structure with a metal: the metal's oxidation state, its dⁿ count and the complex's electron count (18 for a closed shell), with its covalent bond classification (ML₃X for Wilkinson's catalyst). Each ligand is listed as L (gives two electrons), X (shares one) or Z (takes two), with the electrons it gives counted both ways: **Neutral** (covalent: the metal atom's electrons plus one per X and two per L) and **Ionic** (the metal ion's d electrons plus two per X⁻ and per L). Both give the same total. (**Settings ▸ Analysis ▸ Electron counting** can show only one of the two columns.) It reads ligand labels (PPh3, CO, Cl, Cp, COD, dppe, acac…), drawn ligands, hapto (η) bonds (η⁵-Cp is L₂X, η⁶-arene L₃, η³-allyl LX), dative arrows (to the metal: L; from the metal to a Lewis acid such as BF₃: Z), anionic donors drawn with their charge (cyanide as C⁻≡N or Cl⁻, by an arrow, a bond or a label: X, so [Fe(CN)₆]⁴⁻ is Fe(II), 18 electrons; a neutral ligand drawn with separated charges, such as CO as C⁻≡O⁺, stays L), bridging ligands (a μ-Cl is X to one metal and L to the other), metal–metal bonds (one electron to each metal) and charges. A carbene drawn M=C counts as an alkylidene (X₂), so Grubbs' catalyst comes out Ru(IV), 16 electrons; drawn M–C with a lone pair (singlet) on the carbon, or as an NHC, it is L. A metal label with its ligands written in (PdCl2, Pd(PPh3)4) is counted too, in square brackets or not, with its counterions before or after it (K2[PtCl4], [Cu(MeCN)4]PF6, [Ru(bpy)3]Cl2·6H2O): these give the complex its charge, and a note says they, and solvent after a dot, are not counted as ligands. Ligand types, the oxidation state and the charge can be set by hand in the Side Panel (see [Electron Count in the Side Panel](Canvas-Analysis-Panel#electron-count-in-the-side-panel)).
- **Properties**: cLogP, molar refractivity, TPSA, H-bond donors and acceptors, rotatable bonds, heavy atoms, Fsp3, and estimates (treat these as rough guides): boiling and melting points (Joback method), water solubility as logS and mg/mL (Delaney's ESOL; left out above 55 mol/L, the molarity of water itself, and shown as > 1000 mg/mL above that mass), the most acidic pKa and the most basic pKaH with the group each belongs to (Perrin, Dempsey and Serjeant's Hammett and Taft rules, typically within 0.5–1 unit). **Critical point and thermochemistry** opens Joback's critical temperature, pressure and volume, gas-phase ΔHf°, ΔGf° and Cp, ΔHvap and ΔHfus, with vapor pressure and Henry's law constant at 25 °C calculated from them. **All pKa sites** lists every acidic and basic group when there are more than two. In Spreadsheet mode the same estimates are columns: `LOGS`, `PKA`, `PKAH`, `BP` and `MP`;

Buttons put text under the structure:

- **Attach descriptors**: the formula and masses (and the name, when **Name** is checked), which follow the structure and update with it. The gear beside it opens their settings;
- **HRMS text** (the *m/z* icon at the end of the m/z row): an ACS-style line such as `HRMS (ESI) m/z: [M + H]+ Calcd for C8H11N4O2 195.0877; Found 000.0000.` Type your found value over the zeros;
- **Anal. text** (the % icon at the end of the elemental analysis row): an ACS-style elemental analysis line.

Everything they insert is ordinary text you can change.

A structure with R groups (R1, R2, X, Ar, also inside labels such as OR1) shows only its core: the formula is written C7H5O·R (core only), with no masses, since R could be anything. **R-Group Table…** calculates each compound. A structure with an element list such as [Cl, Br, I] shows no masses either, since it stands for several compounds; **Expand Generic Structure…** draws each one.

### Electron Count in the Side Panel

Select a metal complex (a structure with one transition metal, groups 3 to 12, and its ligands) and the Side Panel shows **Electron Count** under the style settings. For a structure with more than one metal (a dimer such as Mn₂(CO)₁₀), select one metal atom on its own to see its count. The section shows:

- a summary, such as **Rh(I), d⁸, 16 electrons** · ML₃X;
- a quiet note on how the count compares with the one expected, such as "16 of 16 expected: usual for square planar d⁸". The count expected is 18 (the 18-electron rule), or 16 for a d⁸ metal of groups 9 to 11 (Ni, Pd, Pt, Rh, Ir, Au(III)) with four ligands, which is usually square planar (Miessler, Fischer and Tarr, *Inorganic Chemistry*, 5th ed., sections 13.3 and 10.6, p. 396). The note is only in the panel, never in the drawing;
- a table of the metal and each ligand (repeats on one row, as PPh₃ ×3) with its **Type** and the electrons it gives counted **Neutral** and **Ionic**, then the total. The "i" by the title explains the two ways of counting. **Settings ▸ Analysis ▸ Electron counting** picks **Both** (the two columns, as the program comes), **Neutral Ligand** or **Donor Pair (Ionic)**; with one chosen, the table, the Analysis panel's count and **Insert as Table** show only that column and its total. The summary line is the same either way.

Everything in it can be changed by hand, and each change is one Undo step:

- **Type**: choose another type for a ligand (L, X, Z, LX, L₂, L₂X and so on) when the automatic one is wrong for how it bonds. The choice is kept for that ligand on that metal (by its name and its automatic type, so a bridging Cl's X row and L row, or an amine N and an amide N, are set apart), saved with the drawing, and used by the Analysis panel too. **Reset Types** goes back to the automatic types (it is turned off when no ligand there has a type set by hand).
- **Oxidation State**: Auto (the number of X ligands plus the charge) or a value you choose, from −4 up to the metal's group number (at most +9). The neutral count does not depend on it; the ionic count does, so the two totals differ when the value chosen doesn't fit the ligand types, and a quiet note under the table says so.
- **Charge**: the complex's charge, from the charges drawn on it or the counterions typed in its label. Type another (−8 to +8) to count it with that charge without changing the drawing; clear the box to use the drawing's again. A charge out on a ligand's arm, away from the metal (the sulfonate of a water-soluble phosphine, say), is part of the complex's charge but takes none of the metal's electrons, so it is left out of the oxidation state and the count, with a note in the Analysis panel saying so. An O, S or N bonded only to metals is counted as oxide, sulfide or nitride (O²⁻, S²⁻, N³⁻), so permanganate drawn with one O⁻ is Mn(VII). When such an atom is drawn with a smaller charge (O⁻ rather than O²⁻) on a metal drawn with a + charge, a note in the Analysis panel says how it was read, since a hydroxide drawn without its H looks the same; draw the rest of the ligand, or set its type or the oxidation state by hand, and the note goes. (P, Se and Te are read the same way, as phosphide, selenide and telluride.)
- **Expected Count**: Auto, 18, 16, 14, or **Other…** to type any number from 2 to 30.

**Insert as Table** puts the count beside the structure as an ordinary table (the rows above, with the columns the Electron counting setting shows, the oxidation state and charge, the note when the totals differ, and the summary on the last row): to the right of the structure's labels, or below it when something is in the way, clear of other objects and on the slide. One step to undo. It is a copy: it doesn't change when the structure does, and you can edit it like any other table.

### Choosing what the panel shows

The gear at the top of the panel customizes it in place: each row gets a grip to drag it up or down and a box to show or hide it, and **Done** restores it. **More Settings…** (or **Settings ▸ Analysis**) has the rest, and both change the same settings, so they always agree:

- **Panel rows**: the same rows, plus the decimal places of the exact mass, MW, m/z and elemental analysis, the units for temperatures (°C, °F, K) and vapor pressure (kPa, mmHg, Pa, bar), whether names are calculated automatically, and whether each structure is looked up on PubChem automatically for its measured values (off at first: it sends the structure's SMILES to PubChem).
- **Add Lab Calculation…**: a row that calculates an amount of what is selected, given in mmol, mol, equiv (with the reaction's scale), mg, g, µL or mL. Choose what it shows (the mass, the neat volume from the density, the amount in mmol, the volume of a solution of a given molarity) and to how many significant figures, and whether it appears in the panel, the ribbon box and attached descriptors.
- **Ribbon box**: the three lines under the formula in the Canvas ribbon's Analysis box (Classic ribbon), and the one value beside it in the Simplified ribbon. Any row can go there.
- **Attached descriptors**: what **Attach descriptors** puts under a structure, in what order, the words before each value ("Exact Mass:") and its decimal places, with a preview. Descriptors already in a drawing keep what they show; the Style panel changes one structure's.

With nothing selected, the panel shows the structure you last drew on. Clearing the selection (clicking empty space, or Undo back to nothing selected) clears the panel until you draw again.

**Look up on PubChem** (needs the internet) sends the structure to PubChem, the free NIH database, and shows its common and IUPAC names, CAS number(s), its CID (click it to open the PubChem page), GHS hazards (signal word, pictograms and H statements) and measured physical data. **Name caption**, **CAS caption** and **Hazards caption** put that information under the structure. A structure is only sent when you click the button, unless you turn on the automatic lookup in **Settings ▸ Analysis** (off at first).

### Predicted NMR


**NMR (predicted)** in the Analysis panel lists the predicted shifts for the structure, one nucleus at a time (pick ¹H or ¹³C, and the solvent; ¹⁹F and ³¹P appear too when the structure has fluorine or phosphorus). Each row gives the shift with its expected error (±), the number of hydrogens or carbons, and the atoms (numbered as on the drawing with **Show on Drawing ▸ Atom Numbers**). For ¹H, the **Mult., J (Hz)** column gives the predicted multiplicity and coupling constants, and **Peak Report** and **Copy as SI Text** write them the way an SI does: δ 6.31 (dt, *J* = 15.5, 6.8 Hz, 1H). ¹⁹F and ³¹P shifts come from atoms with the same surroundings in NMRShiftDB2 and published lists (NMRexp); Peak Report and Copy as SI Text add their lines (¹⁹F at 376 MHz and ³¹P at 162 MHz for a 400 MHz instrument), as proton-decoupled shifts without couplings. When the two protons of a CH2 differ (next to a stereocenter, or on a ring), they are listed as two rows, downfield first, on every quality; which proton is which is not predicted. OH, NH and SH protons are not predicted, since their shifts move with concentration, water and temperature; they are left out of the list, the spectrum and the SI text (the **i** by **δ (ppm)** says so). Check Data still matches a measured OH or NH peak to its group.

On the Canvas ribbon, **Chemistry ▸ Predict NMR** drops down Predict ¹H NMR, Predict ¹³C NMR, Show on Drawing and Spectrum Window. **Chemistry ▸ NMR** in the menus has all of the NMR commands, Solvent…, Check Data… and NMR Settings… included.

The NMR section stays closed until you open it, so selecting things stays quick; check **Predict NMR as soon as a structure is selected** in **Settings ▸ NMR Prediction** to have it predict with every selection. The same page sets the default quality, solvent and spectrometer frequency, and the ppm range the spectra are drawn over: ¹H from −0.5 to 10 ppm and ¹³C from −5 to 200 ppm unless you change them. A peak outside the range widens it. NMR prediction is in the desktop app only.

Above the list is the predicted spectrum. Hover a row to see its peaks, or a peak to find its row and atoms. **⤢** opens it in a window you can move and resize. The bar at its top has the **Solvent**, **Check Data…** (opens the paste box for a measured list), the gear for **NMR Settings**, the view buttons and the arrows that step from signal to signal. Moving around the spectrum works as in most NMR programs:

- **Zoom to a range**: drag across the spectrum. The range is shaded while you drag (Esc drops it); when you let go it fills the window and the peaks are scaled so the tallest one in the range reaches about three quarters of the height. A short drag counts as a click.
- **Show everything**: double-click (double-tap on a touch screen), **Reset View**, or 0.
- **Peak height (intensity)**: the mouse wheel over the spectrum, or a pinch on a trackpad or touch screen, makes the peaks taller or shorter; the baseline stays where it is and the ppm range doesn't change. Without a wheel: **+** and **−** in the bar (or the + and − keys), the Up and Down arrows once the spectrum has been clicked, or drag up or down along the spectrum's left edge.
- **Move along** while zoomed in: Shift+drag, drag the ppm scale under the spectrum, scroll sideways on a trackpad, or the Left and Right arrows once the spectrum has been clicked. It stops at the ends of the spectrum, and the peak heights are fitted again to the range now showing (keeping any intensity you set). A range with no peaks says so.

Each nucleus keeps its own view while the window is open, and resizing the window keeps the ppm range shown; a new prediction or another structure starts from the full spectrum again. The trace is maroon, or dark blue if you prefer (**Spectrum color** in **Settings ▸ NMR Prediction**), drawn just above the ppm axis. Pick the spectrometer frequency (300–800 MHz; the panel's small spectrum follows it) and the quality (**Settings ▸ NMR Prediction** sets it too):

- **Fast**: first-order multiplets;
- **Balanced** (default): coupled protons simulated exactly in groups of up to 8, so roofing and second-order patterns such as AA′XX′ look as they would measured;
- **Accurate**: groups of up to 10 and couplings from the 3-D conformers. The H on one carbon are simulated together, so a CH3 counts for less than three separate protons, and a large group runs in the background: the first-order spectrum shows at once and the exact one replaces it when ready (usually within a second; up to about two seconds for long chains and cage compounds such as adamantanes).

In a crowded group (long alkyl chains, cages), the weakest couplings to protons outside the group are left out so the spectrum stays quick to draw; equal couplings (as at the two ends of a symmetric molecule) are kept or left out together. Where a fluorine's coupling would be left out, the group is drawn as first-order multiplets instead, with every coupling, as on **Fast**.

**Copy as Picture** copies the spectrum as it is shown (range and peak height); **Insert on Canvas** adds it to the drawing as a picture.

Peaks on the predicted spectrum carry labels. In **Settings ▸ NMR Prediction**, pick any of the atoms, the shift (a range for a multiplet), the multiplicity, the number of H and the *J* values, the label size, and where the labels go: above each peak one part per line, all on one line along the top, or upright. With **show only the first part** checked, each peak shows just its first part until you hover it.

**Check Data** compares your measured peak list with the prediction. Paste the list as an SI writes it, for example `1H NMR (400 MHz, CDCl3) δ 7.30 (d, J = 8.7 Hz, 2H), …` (a ¹H and a ¹³C list in one paragraph both count) and click **Check**. Each measured peak is matched to the atoms it most likely belongs to, and the panel lists what needs a look:

- how many predicted signals were found, and whether the integrals add up to the structure's hydrogens (a peak with no integral counts as 0 H, and is named);
- peaks with no match in the structure, named when they sit on the solvent's residual or water peak, or a shift in a table you imported into the Knowledge Base (such as your copy of a published impurity table);
- peaks further from their prediction than the expected error allows;
- predicted signals with no peak (OH and NH are only noted, since they exchange);
- multiplicities or coupling constants that differ from the prediction.

Hover a line to see its atoms. The **⤢** window then shows the measured list against the prediction, with matched peaks joined and the problem peaks labeled. A pasted multiplet given as a range (7.56 – 7.48, m) is drawn as a smooth flat-topped hump. Pick how the two are drawn in the window or in Settings: **Inverted** (measured above, prediction mirrored below), **Stacked** (both upright) or **Overlay** (one baseline, in two colors). The slider sets the measured trace's height, **◀ ▶** (or the arrow keys) zoom to each signal in turn, **−**, **+** and **Fit** (or −, + and 0) zoom, and dragging pans; a line under the pointer reads out the ppm.

**Save to Library** keeps the predicted peak report, and the measured one you pasted into Check Data, with the compound in the Compound Library (it adds the compound if needed). **From Library** in the Check Data box fills in the saved measured report. The library's **Edit…** dialog lists a compound's saved spectra, to copy or remove. **Edit** changes the list; **×** clears the check. Coupling constants come from the 2D structure on Fast and Balanced, so protons on rings use averaged values there; Accurate takes them from the 3-D shape.

## Mass fragmentation

Pick the mass fragmentation tool (the dashed line through a bond) and drag a line across one or more bonds, or click a single bond (dative, ionic, hydrogen and partial bonds are not broken). A dashed line is drawn and each piece gets a caption with its formula and exact mass, placed clear of the structure. They are ordinary captions, so you can move or retype them.

A group on a variable attachment (a bond that ends in the middle of a ring) is weighed on one of that ring's atoms, in place of one of its hydrogens, so it goes with the ring's piece. No line is drawn, and a message says why, when the line breaks that ring itself, as which piece the group is in then depends on where it is, or when the ring has no hydrogen left for it.


← [Page, styles and colors](Canvas-Page-and-Styles) · [Canvas](Canvas) · [Pictures, hand drawings and references](Canvas-Pictures-and-References) →

---

<sub>This page is made from [docs/guide/drawing.md](https://github.com/nathanohare/Chemweave/blob/main/docs/guide/drawing.md) in the repository. To change it, edit that file: the wiki is rebuilt from it after each update, which replaces edits made here.</sub>
