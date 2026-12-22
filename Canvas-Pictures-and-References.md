← [Analysis panel](Canvas-Analysis-Panel) · [Canvas](Canvas) · [Toolboxes and right-click menu](Canvas-Toolboxes) →

## Structures from pictures and hand drawings


**File ▸ Import ▸ Import Structures from Picture…** reads the structures in a picture and places them as real, editable structures: a photo or scan of a hand drawing, a screenshot, or a figure saved from a paper. With a picture selected on the drawing, it reads that picture instead (also on the picture's right-click menu: **Read Structure from Picture…**). **File ▸ Import ▸ Paste Picture as Structure** reads a picture on the clipboard, such as a screenshot of a paper.

A window shows each picture beside the structure read from it and its SMILES. Check each one: the chemistry engine checks every structure, and ones it can't read, ones with groups the app doesn't know, and ones the reader was unsure of are marked ⚠. Type a correction into the SMILES box and press Enter, clear ones you don't want, then **Place**.

To convert what you drew in Chemweave with the Pen, see [Convert Ink with AI](Canvas-Toolbox#convert-ink-with-ai).

Two readers can read pictures:

- **The structure reader on this computer** (desktop app). Nothing is sent anywhere. The first time, it downloads about 140 MB once (the MolScribe model, MIT license). It reads printed structures well (most journal and patent drawings) but few hand drawings.
- **Your own AI model** (Claude, ChatGPT, Gemini or another), linked in **Edit ▸ Settings ▸ AI and Online** with your API key. It reads hand drawings far better. Pictures are sent to it only when it reads them, and the cost goes on your account there. When one is linked, photos and scans go to it first, and each picture has a button to read it with the other reader. In the browser version, only an AI model can read pictures.
  - **Local only** (in the same settings): check it to make sure nothing leaves your computer. Only a model running on this computer (Ollama or LM Studio, chosen under Other with a localhost address) is asked, and a request to any other address is blocked before it is sent, in the app and in the browser alike. Use it for unpublished structures.

**File ▸ Import ▸ Import Structures from PDF…** finds the structures in a paper, SI or thesis and offers them in the same window, each marked with its page. Text, arrows and pictures that turn out not to be structures are put aside (check **Show … pictures that don't look like structures** to see them), and none are checked at first: check the ones you want, then **Place**. A PDF of more than 40 pages is read a part at a time; you choose the pages. PDFs are read by the structure reader on this computer, so nothing is sent anywhere unless you choose your AI model or press a **Read with** button.

## Pictures and tables

**Insert ▸ Picture…** puts a picture on the drawing (or drop a picture file on it). Drag a corner to resize it; it keeps its proportions unless you hold Alt. **Insert ▸ Picture Tools ▸ Crop Picture** crops it. **Insert ▸ Table…** adds an ACS-style table (rules above and below the heading row and under the last row) of the rows and columns you ask for; double-click a cell to type in it, and use the Style panel to change its lines, rows and columns (each column can line up left, centered or right; new tables start centered). Drag a structure into a cell to put it there: the cell grows to fit it, it sits centered at the top of the cell with any text under it, and it moves with the table. Drag it out to remove it from the cell.

## References as text

**Insert ▸ References ▸ Formatted Reference…** puts references on the canvas as formatted text: check them in any open document or presentation (or look one up with **By DOI…**), pick the citation style, write them in full or short (journal, year, volume, page), and number them if you like. The text is ordinary text afterwards. **Insert ▸ Reference Manager…** shows the references of every open file.


← [Analysis panel](Canvas-Analysis-Panel) · [Canvas](Canvas) · [Toolboxes and right-click menu](Canvas-Toolboxes) →

---

<sub>This page is made from [docs/guide/drawing.md](https://github.com/nathanohare/Chemweave/blob/main/docs/guide/drawing.md) in the repository. To change it, edit that file: the wiki is rebuilt from it after each update, which replaces edits made here.</sub>
