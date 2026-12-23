One per series folder and per language, edited on the series page. It holds:

- **Terms**: the translation of each name, place, skill or title.
- **Who says tu or vous** to whom.
- **Style notes**: your instructions for the translator.

Claude follows the glossary, and adds to it as it translates. Changing it doesn't touch files that are already
translated: correct those in [Review](Review-and-corrections).

To save plan usage, Claude only gets the terms the text mentions: one uncommon word of a term is enough, so a term
still comes along when the scan misreads its other words. The style notes and who says tu or vous always go.

## Glossary of all series

For what holds everywhere, such as honorifics or game words, open **Settings**, then
**Glossary**. It has the same terms, tu or vous pairs and style notes, for each language.

Every translation follows it together with the glossary of its series:

- A term or pair in the series' own glossary replaces the shared one with the same name.
- The shared style notes come first, then the series' own.
- Terms the shared glossary already has are not added again to a series while it translates.
- Each series glossary lists what it also follows, under its heading.

On the command line, name the glossary with `--series "Hell Mode"`.
