# The console

SETUP chooses the terminal: **VT100** (the default), **VT52** or **ADM-3A**. Install your programs for the same one; WordStar, Turbo Pascal and most CP/M software list both. You can switch at any time, and the screen is kept.

- **VT100:** cursor moves and addressing, erasing, bold, dim, underline, blink and reverse video, scroll regions, inserting and deleting lines and characters, and cursor and status reports.
- **VT52:** `ESC A B C D` moves (stopping at the edges), `ESC H` home, `ESC I` reverse line feed, `ESC J` / `ESC K` erase to the end of the screen or line, `ESC Y` row column addressing and `ESC Z` identify. The 80th column is overwritten, not wrapped. `ESC <` makes it a VT100, as on the real one; the graphics set and keypad modes are ignored.
- **ADM-3A:** `ESC =` cursor addressing, `^Z` clear, `^^` home, and `^H ^J ^K ^L` moves. The 80th character wraps at once, as on the real terminal. It also accepts the extensions that later ADM-compatible terminals added and many CP/M programs send:
  - `ESC T` / `ESC Y` erase to the end of the line or the screen;
  - `ESC *` clears the screen;
  - `ESC E` / `ESC R` insert or delete a line;
  - `ESC Q` / `ESC W` insert or delete a character;
  - `ESC )` / `ESC (` half intensity;
  - `ESC G n` and `ESC B n` / `ESC C n` attributes.

The arrow keys send WordStar's `^E ^X ^S ^D`, VT100's `ESC [ A …`, VT52's `ESC A …` or ADM-3A's `^K ^J ^H ^L`. Terminal arrow keys follow the terminal when you switch.
