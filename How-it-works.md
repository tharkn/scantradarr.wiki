1. A detector finds the speech bubbles and the text.
2. The text is read by Apple Vision on a Mac, or RapidOCR on Linux, one text box at a time. The neighbouring text boxes
   and what lies outside the box's own bubble are painted over first, so a neighbour's letters are not read as its own.
   Claude reads what is unclear.
3. Claude translates the chapter, following the glossary.
4. The English is erased (plain fill, or LaMa over drawings) and the translation is lettered in its place.

Each step is kept in the database, so a stopped translation picks up where it was. Claude runs through Claude Code
and uses the limits of your Claude plan. The text of the pages, and crops of the unclear parts, are sent to Anthropic;
everything else stays on your machine.

## Models

They are not in the image. The app downloads them into `models/` of the data folder the first time it needs them (about
320 MB), from public files that need no account, and refuses any file whose checksum is not the one in `model_files.py`.
