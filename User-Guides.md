# User guides

## Keys

| Key | What it does |
|---|---|
| `^C` | Warm start: CP/M logs the disks in again. On a phone, the **^C** button in the key row. Press it after changing a disk |
| `^S` | Pauses the output (any key goes on) |
| `^P` | Echoes the console to the printer |
| `^X` | Cancels the line you are typing |
| `Tab` | Is sent to CP/M like any other key. It does not switch terminals; that is SETUP |

Typing reaches the machine wherever the focus is on the page, except in form fields. The arrow keys follow SETUP's *Arrow keys* choice: WordStar's `^E ^X ^S ^D`, VT100's, VT52's or ADM-3A's.

## Using CP/M 3

CP/M 2.2 boots by default. CP/M 3 (CP/M Plus) is a bootable disk on the shelf:

1. Open the **SHELF** tab and choose the drive **A:** in the *Floppies go into* box.
2. Click **INSERT IN A:** on the *CP/M 3* disk.
3. Press `^C` at the prompt (on a phone, the **^C** key button). The loader starts and reads `CPM3.SYS`. **RESET**, a cold start that boots again from A:, works too.

You get CP/M 3's own commands (`DIR`, `PIP`, `SHOW`, `SET`, `DEVICE`, `HELP`, `ED`, `DATE`), the same drives (A: to D: and I:) and about 53K for programs. `DATE` shows the host's clock.

![CP/M 3 booted from the shelf](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/cpm3.png)

To go back to CP/M 2.2, insert the *CP/M 2.2* disk in A: and press RESET. More in [docs/cpm3.md](https://github.com/cstroie/digital-rerun/blob/main/docs/cpm3.md).

## Speed

The selector in the front strip sets the Z80 clock: 2, 4 (the default) or 8 MHz, or *max*, as fast as the browser goes. The machine costs nothing while CP/M waits for a key.

## The lights

- **POWER**: on.
- **RUN**: bright while the machine works, dim while it waits.
- **A, B, C, D, I**: one per drive, lit while the drive is read or written.
- **PRN**: lit while the printer prints.

## More

[[Drives and Files|Drives-and-Files]] · [[Shelf]] · [[Console]] · [[Printer]] · [[Snapshots]] · [[Debugger]]
