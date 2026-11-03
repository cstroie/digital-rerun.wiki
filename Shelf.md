# The shelf

![Zork I running in DigitalRerun](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/zork.png)

The SHELF tab is the disk collection. INSERT puts a fresh copy into a drive: floppies into the one you choose, hard disks into I:. Then press `^C` so CP/M sees it.

| Disk | What it is | Try |
|---|---|---|
| CP/M 2.2 | the system disk | `DIR` |
| CP/M 3 | CP/M Plus, non-banked, a bootable disk: insert it in A:, press `^C` | `DIR`, `SHOW`, `DATE` |
| Zork I, II, III | the Infocom trilogy (MIT licence) and the Vezza interpreter | `PLAY` (or `VEZZA ZORK2.Z3`) |
| Colossal Cave, Moonglow, Cat's Eye, The Fantasy Dimension, Submarine Sabotage | five freeware Z3 adventures, one disk each | `PLAY` |
| Curses, Aisle, 9:05, Photopia, Shade, Spider and Web, Suveh Nux | seven freeware Z5 games from the IF Archive, one disk each | `PLAY` |
| Z80-μLM | HarryR's tiny language model: 2-bit weights and 16-bit integer maths in a 40K `.COM`. `CHAT` answers a short line; `GUESS` is 20 questions answered YES, NO or MAYBE (MIT or Apache-2.0) | `CHAT`, then `hello`; or `PLAY` |
| Forth-83 (F83) | Laxen and Perry's Forth-83 (public domain), on a 400K disk with the kernel, extension and utility sources | `F83`, then `2 3 + .` |
| BBC BASIC (Z80) | R.T. Russell's BASIC (zlib licence), with MANDEL, PRIMES, GUESS and BANNER | `BBCBASIC`, `LOAD "PRIMES"`, `RUN` |
| BDS C 1.60 | the first C compiler for CP/M (public domain) | `CC HELLO`, `CLINK HELLO`, `HELLO` |
| HI-TECH C 3.09 | an ANSI C compiler, on a 4 MB hard disk for I: (free for any use) | `C -V HELLO.C`, `HELLO` |

Every game disk has a `PLAY` command that types the `VEZZA game.Z3` line for you. (CP/M 2.2 has no `.CMD` programs; `PLAY.COM` puts the command in the CCP's buffer and lets it run, as if you had typed it.) Each shelf disk is built from its files when you insert it (`disks/shelf/`, listed in `disks/shelf.json` by `tools/build.js`), and the app keeps the files for offline use.

Only software that may be shared is on the shipped shelf. For your own, there are three ways, none of which puts it in the app:

- **My disks** (in the SHELF tab) holds your own disks, kept in this browser only, so software you own but may not share (WordStar, MBASIC, Turbo Pascal) never leaves your devices:
  - **KEEP A DISK** copies a drive's disk there;
  - **IMPORT .DSK** adds an image from your device;
  - **FROM FOLDER** makes a disk from a folder on your device. The files in the folder go to user 0 and subfolders named `1` to `15` to those user areas; names CP/M cannot hold are shortened, text files get CP/M line ends, and the smallest of the 8", 400K 5¼" and hard disk formats that holds it is used. (A desktop browser is needed: phones mostly lack the folder picker.)
- **Private shelf** (also in the SHELF tab) is a catalog on your own web server, for a collection too big for one browser or shared by several devices. Its disks are fetched when you insert them and are never kept by the app. Build the catalog from your files with `node tools/private-shelf.js`: Z-machine story files (Z1 to Z8 and the DOS `.DAT` files) become game disks with Vezza and `PLAY`, and every folder under `disks/` becomes a disk as FROM FOLDER makes it. See [docs/private-shelf.md](https://github.com/cstroie/digital-rerun/blob/main/docs/private-shelf.md) for the catalog format, serving it over https and CORS, and the optional token.
- **Drives**: ADD FILES, LOAD and drag and drop work on any disk, as before.
