# The printer

The FX-80 strikes dots from its own 9-pin font onto 9½" fanfold sheets. From the PRINTER panel you can download the sheets as PNG or print them (or save as PDF), and TEAR OFF starts a fresh sheet. It understands:

- CR, LF, FF, BS, HT;
- SO/DC4 (enlarged for one line), SI/DC2 (condensed);
- `ESC E/F` emphasized, `ESC G/H` double-strike, `ESC 4/5` italic, `ESC -` underline;
- `ESC W` enlarged, `ESC S/T` super- and subscript, `ESC M/P` elite and pica, `ESC !` master select;
- `ESC 0 1 2 3 A J` line spacing;
- `ESC C N O` form length and skipping the perforation;
- `ESC D` tabs, `ESC l Q` margins;
- `ESC K L Y Z *` bit images;
- `ESC @` reset;
- codes `80h`–`FFh`, which print in italics.

Other sequences are skipped together with their parameters.
