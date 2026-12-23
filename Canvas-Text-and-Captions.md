← [Toolbox](Canvas-Toolbox) · [Canvas](Canvas) · [Moving and rotating](Canvas-Moving-and-Rotating) →

**On this page:** [Typing an atom label](#typing-an-atom-label) · [Text read as chemistry](#text-read-as-chemistry) · [Links in text](#links-in-text) · [Linking text to a structure](#linking-text-to-a-structure) · [Rotating text](#rotating-text)

## Text and captions

Pick the text tool (`t` over empty space) and:

- **click an atom** to type a label such as OMe, CO2Et or NHBoc;
- **click empty space** for a one-line caption. If all you type is an atom, a formula of one atom or a group (N, NH2, H2O, Cl, OMe), it becomes an atom with that label when you finish, as if you had drawn it: a ring or bond drawn on it takes it in (the benzene ring tool on N makes pyridine). On its own it means just what you typed, with no hydrogens left unshown (N is a nitrogen atom, not NH3); once bonded, its hydrogens are calculated like any atom's (a bond from N makes NH2). Typed beside the end of a bond, it becomes the atom at that end instead. Press Ctrl+Z immediately to keep it as text. A compound of more than one atom (CH2Cl2, DMAP), an ion and text over or under a reaction arrow stay text;
- **drag across empty space** to make a text box that wraps its lines. Drag the small handle on its right side to make it wider or narrower.

Double-click a caption to edit it again. Press Esc to finish. If you'd rather finish with Enter, set **Edit ▸ Settings ▸ Typing and Proofing ▸ Finish typing text from the Text tool with** to **Enter**: Enter then finishes the text, and Alt+Enter (Option+Enter on a Mac) starts a new line. This works wherever you draw: Canvas, structures in documents and spreadsheets, and text boxes on slides.

### Typing an atom label


The label box opens right on the atom: its first letter sits where the atom is, in the label font, and the box grows as you type. Counts drop and charges rise as you type them (CH₂CO₂Me, NH₃⁺), just as the label will show. Press Enter or click away to finish.

- To raise or lower other characters, select them in the box and press **Ctrl+Shift+=** (raise) or **Ctrl+=** (lower). Press it again to restore them. The marks are saved in the .cdxml file, so ChemDraw shows them too.
- Part of a label can be **bold**, *italic* or underlined (the *i* of *i*-Pr, a bold Boc): select the characters in the box and press **Ctrl+B**, **Ctrl+I** or **Ctrl+U**, or the Bold, Italic, Underline, Subscript and Superscript buttons on the Home tab. With nothing selected, the button sets the style of what you type next. The styles are kept in .cdxml (as ChemDraw's own text styles), PowerPoint, Word and Excel files.
- **Repeat label:** after typing a label (say NHAc), right-click another atom and choose **Repeat “NHAc” Label** to give it the same label, raised and lowered characters included. Right-click one of several selected atoms and it labels them all (the menu says how many). It is also in **Edit ▸ Keyboard Shortcuts…** as **Repeat Last Label**, with no key to start: give it one and it labels the selected atoms, or the atom under the pointer.
- An R group's number is raised wherever it is in a label or in text in formula style: R1 shows as R¹, OR1 as OR¹, CO2R1 as CO₂R¹, N(R1)R2 as N(R¹)R². A number that counts R groups on an atom stays lowered (NR₂, PR₃, SiR₃, and BR₃ or SiR₄ as a formula of its own). **Edit ▸ Settings ▸ Typing and Proofing** turns this off, and has a second choice that raises R numbers in regular text too, as you type each word.
- **Edit ▸ Settings ▸ Structure Drawing ▸ AutoFormat alkyl isomer prefixes** picks how the n-, i-, s- and t- of alkyl groups are written: as typed (the standard), tBu, *t*Bu with the prefix in italics, t-Bu, *t*-Bu, or with the prefix raised in italics and no dash (O<sup>*t*</sup>Bu). A sample beside the list shows the style selected. Atom labels and text boxes take the style as you finish typing them, wherever the group sits (OtBu becomes O*t*-Bu, N(iPr)2 becomes N(*i*-Pr)2, KOtBu in a text box becomes KO*t*-Bu). When you pick a new look you are asked whether to change the labels and text already in the drawing too (one undo step). Only the style changes: a label still means the same group, and CDXML, pictures and Office files keep it. A dash is never put in or taken out where the letters would read as an element, so PtBu3 stays as it is.

While you type, a bar along the top of the drawing has bold, italic and underline, subscript and superscript, **formula style**, **(R)** (stereodescriptors in italics), font, size and color, alignment, bullets and numbering, indents, line and paragraph spacing, and a set of Greek letters and symbols (**αΩ**). It sits along the top so it never covers what you have drawn; **View ▸ Window and Colors ▸ Text Formatting Bar** can float it just above the text instead, or hide it (the keys below still work).

Useful keys while typing:

| Key | Does |
|---|---|
| Ctrl+B, Ctrl+I, Ctrl+U | Bold, italic, underline |
| Ctrl+= or F9 | Subscript |
| Ctrl+Shift+= or F10 | Superscript |
| Ctrl+F | Formula style |
| Tab, Shift+Tab | Change the level of a list item |
| Ctrl+Shift+V | Paste as plain text |

Text pasted on a drawing or a slide takes the drawing's own font and size. To keep the fonts and sizes it was copied with, use **Home ▸ Paste ▾ ▸ Keep Source Formatting**.

Formula style writes CH3CO2H with its numbers lowered and raises a charge (NH4+, TfO-), as ChemDraw does. A hyphen in a name stays on the line (Red-Al). To raise a charge's number, select the ions and use **Raise Charge Digits** (the X²⁺ button beside Formula style in the Font group of every mode, and on the right-click menu of text): Fe₃⁺ becomes Fe³⁺ and SO₄₂⁻ becomes SO₄²⁻, while a count stays a count (NH₄⁺, BF₄⁻). Where the digit could be either (N3-: nitride or azide), it is left as typed and the status bar says so; select the digit and use Superscript.

As you type, common chemistry is tidied for you: CH2Cl2 gets its subscripts, `0 oC` becomes 0 °C, `1H NMR` gets its superscript, and the letters of a stereodescriptor go italic as the name goes on ((*S*)-proline, (2*E*,4*Z*)-). Compound numbers can go bold as you type them, (**4**) or compound **4a**: check that in **Edit ▸ Typing and Spelling…** (it is off at first, so list items such as (1) stay plain). Press Ctrl+Z immediately to undo just that change. Misspelled words get a red underline and formatting slips (a hyphen in a range, a number run into its unit) a blue one; right-click for suggestions. **Edit ▸ Typing and Spelling…** turns these helpers off, adds your own replacements (`rxn` → reaction) and edits your dictionary.

![Right-clicking marked words in a caption: CH2Cl2, 5mL, 10-15, 1H and CDCl3 get their formatting fixed, and two misspellings are corrected](https://raw.githubusercontent.com/nathanohare/Chemweave/main/docs/images/spelling.gif)

You can paste formatted text from Word into a text box; bold, italic, subscripts, colors and lists come across.

### Text read as chemistry

A caption or text box whose whole text is a formula (CH2Cl2, Cs2CO3, NaBF4), an ion (BF4⁻, PF6⁻, OTf⁻, NBu4⁺, Na⁺) or a reagent, solvent or ligand abbreviation (DMAP, THF, mCPBA, PPh3, dppe, COD) is read as that chemical automatically. A faint dotted line under it shows this on screen (it is never printed or saved). Select it, alone or with structures, and the Analysis panel, **Copy as SMILES** and **Copy as Molfile Text** count it. For the whole drawing (**Save As** MOL, **Export Molfile** with nothing selected, Batch Convert, the alt text of a structure in PowerPoint or Word, an SI Project compound, and a spreadsheet cell's or a document figure's structure and its **Copy as SMILES** and **Copy as Molfile Text**), a text box counts when it is set to Chemical, an ion grouped with a structure (**Format ▸ Group**), or an ion typed beside a charged structure; other typed compounds beside a structure or grouped with it (DMAP, CH₂Cl₂, its name EtOH) are left out unless set to Chemical. Every ion is written once, as drawn, and none is left out: when they don't balance (Mg²⁺ with one Cl⁻ typed), the file keeps them that way, a message says what charge is left over, and Warnings flags the salt; **Chemistry ▸ Labels and Numbers ▸ Expand Label** (right-click ▸ **Expand Label**) draws it as its structure. Ordinary text ("Step 2", "rt, 12 h", "1a") stays text, and so does the text above and below reaction arrows (it keeps its automatic subscripts).

- A counterion typed without its charge (BF4) is still read as that ion, and is flagged in Warnings until the charge is added. Turn on **Edit ▸ Settings ▸ Structure Drawing ▸ Add charges to counterions typed as text** to have the charge added as you finish typing.
- Turn on **Edit ▸ Settings ▸ Structure Drawing ▸ Group counterions with adjacent oppositely charged species as one salt** to have an ion typed next to a structure or ion of opposite charge grouped with it. Grouped, the two count as one salt: one formula and mass, and SMILES with both parts. You can also group them yourself with **Format ▸ Group**.
- Right-click ▸ **Read Text As** (or **Read as** in the Style panel) sets a text box to **Chemical** or **Plain text** by hand, or back to **Automatically**. The Style panel says what the text is read as. A group or atom on its own in a text box (OH, CH3, NO2, CO2H, Cl; on a slide, or typed before this changed) is left as text when read automatically, since it is usually a label; set to **Chemical**, it is read as the radical or atom it stands for (OH is the hydroxyl radical, HO•, 17.01 g/mol).
- Formulas that spell out their hydrogens atom by atom get their double and triple bonds calculated (CH2CH2 is ethylene, HCCH acetylene), and a nitro group inside a formula (CH3NO2, PhNO2) is read as one.
- Saved as CDXML, text read as chemistry is marked for ChemDraw to interpret chemically.

### Links in text

While typing a caption or text box, **Ctrl+K** (or the link button on the text bar) links the selected words to a web page, a DOI, a file or an email address. With the text selected but not being typed, **Insert ▸ Link…** or right-click ▸ **Link…** links the whole caption. **Ctrl+click** a link to follow it. Right-click a link for **Edit Link…**, **Open Link**, **Copy Link** and **Remove Link**. ChemDraw shows linked text as plain text; open the file here again and the links are back.

### Linking text to a structure

Select a caption and a structure and choose **Format ▸ Link Text to Structure** (also on the right-click menu). The text then moves, turns and copies with its structure. With only text selected, it links to the nearest structure. While either one is selected, a dotted gray line shows the link. **Format ▸ Unlink Text** lets it go again. Linked text takes the look and place set in **File ▸ Drawing Style ▸ ID labels and captions**, as if it had been made there: text that reads as a compound ID (12, 3a, S4, iv) becomes an ID label, other text a caption. Its font, size, bold and color change for the whole text; formatting inside it (a subscript, an italic *n*-Bu) stays. **Edit ▸ Settings ▸ Structure Drawing ▸ Text linked to a structure** can leave it where it is, as it looks, instead.

### Rotating text

Select a caption or text box on its own with the select tool, and a round handle appears above it. Drag the handle to turn the text; hold Shift or Alt to turn in 15° steps. When you turn a structure that has captions with it, the captions move around with the structure but stay upright. Labels attached to a structure (ID labels, descriptors) also stay upright.


← [Toolbox](Canvas-Toolbox) · [Canvas](Canvas) · [Moving and rotating](Canvas-Moving-and-Rotating) →

---

<sub>This page is made from [docs/guide/drawing.md](https://github.com/nathanohare/Chemweave/blob/main/docs/guide/drawing.md) in the repository. To change it, edit that file: the wiki is rebuilt from it after each update, which replaces edits made here.</sub>
