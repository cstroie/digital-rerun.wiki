# Quick reference

## Keys

| Key | Meaning |
|---|---|
| `^C` | warm start (on a phone: the **^C** button in the key row) |
| `^S` | pause the output |
| `^P` | echo the console to the printer |
| `^X` | cancel the line |

## Buttons

| Button | Where | What it does |
|---|---|---|
| PASTE | front strip | types the clipboard into CP/M |
| PAPER | front strip | opens the printed paper |
| SHOT | front strip | saves the screen as a PNG |
| SNAP | front strip | keeps a snapshot of the whole machine |
| RESET | front strip | cold start: boots again from A: |
| ADD FILES | DRIVES | copies files from your device to the selected drive (click a drive to select it) |
| LOAD / SAVE / NEW / SYS | each drive | load a `.dsk`, download one, a blank disk, write system tracks |
| LOAD TAPE / SAVE TAPE | DRIVES | the paper tape reader and punch |
| ON LINE, FF, TEAR OFF, PNG, PRINT | PRINTER | the printer ([[Printer]]) |
| PAUSE, CONTINUE, STEP, OVER | DEBUG | the debugger ([[Debugger]]) |

## Commands worth knowing

```
DIR  STAT B:  PIP B:=A:*.COM  ED  ASM  DDT  SUBMIT   CP/M
PIP LST:=FILE.TXT                                    print a file
PIP FILE.TXT=RDR:   PIP PUN:=FILE.TXT                paper tape in, out
PRTDEMO                                              show off the printer
PLAY                                                 start the game on a game disk
```

In Zork, `SAVE` and `RESTORE` keep your progress on the disk.

## Facts

Z80 at 2, 4, 8 MHz or max · 64K · A: to D: 8" floppies and I: a 4 MB hard disk · VT100, VT52, ADM-3A · FX-80 printer · CP/M 2.2 (default) and CP/M 3 · MIT licence, with the licences of the parts that come from elsewhere. Details: [[Technical Specifications|Technical-Specifications]]. The version is in SETUP, under APP.
