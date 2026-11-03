# User Guides

### Console Operations

#### Basic Commands

The CP/M prompt shows your current drive (A:, B:, etc.) and waiting for input.

**Examples**:
- `DIR` - List files on current drive
- `STAT B:` - Show disk status for drive B:
- `PIP A:*.COM B:` - Copy all .COM files from A: to B:

#### Terminal Types

DigitalRerun supports three different terminals, each with unique behaviors:

**VT100 (Default)**:
- Standard CP/M terminal emulation
- Cursor movement, screen addressing, bold/underline
- Most software compatibility

**VT52**:
- Simpler terminal from 1978
- Arrow keys: `ESC A B C D` (stops at edges)
- Special key: `ESC <` switches to VT100 mode
- 80th column overwrites (doesn't wrap)

**ADM-3A**:
- Microterm terminal from late 1970s
- Arrow keys: `^K ^J ^H ^L`
- Cursor addressing: `ESC =`
- Clears screen: `^Z`
- Wraps at 80th character

#### Console Controls

| Control | Description | Effects |
|---------|-------------|---------|
| `^C` | Warm start | Resets CP/M, reloads disk |
| `^S` | Pause | Stops CPU execution |
| `^P` | Printer echo | Sends console output to printer |
| `Tab` | Terminal switch | Cycles through VT100/VT52/ADM-3A |
| `CTRL` | Modifier key | Hold for special keys |

### Disk Operations

#### Drive Management

**Available Drives**:
- **A:, B:, C:, D:** 8" floppy drives (77 tracks, 128-byte sectors)
- **I:** 4MB hard disk (z80pack format)

**Adding Files**:
1. Select a drive (click on drive light in top-right)
2. Click **ADD FILES** or drag files onto the DRIVES panel
3. Press `^C` to reload the disk with new files

**Loading Disk Images**:
- **LOAD** button: Load .dsk (disk image) files
- **NEW** button: Create blank disks
- **SAVE** button: Download disk images
- **SYS** button: Write system tracks to disk

#### Using CP/M 3

CP/M 2.2 boots by default. CP/M 3 (CP/M Plus) is a bootable disk on the shelf:

1. Open the **SHELF** tab and choose the drive **A:** in the *Floppies go into* box.
2. Click **INSERT IN A:** on the *CP/M 3* disk.
3. Do a warm start: press `^C` at the prompt (on a phone, tap the **^C** button in the key row). The loader starts and reads `CPM3.SYS`. **RESET** (a cold start, which boots again from A:) works too.

You get CP/M 3's own commands (`DIR`, `PIP`, `SHOW`, `SET`, `DEVICE`, `HELP`, `ED`, `DATE`), the same drives (A: to D: and I:) and about 53K for programs. `DATE` shows the host's clock. 
![CP/M 3 booted from the shelf](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/cpm3.png)

To go back to CP/M 2.2, insert the *CP/M 2.2* disk in A: and press RESET. More in [docs/cpm3.md](https://github.com/cstroie/digital-rerun/blob/main/docs/cpm3.md).

#### Working with the Shelf

![The SHELF tab](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/shelf.png)


The SHELF tab contains pre-loaded software disks:

**System Disk (A:)**:
- CP/M 2.2 tools: PIP, STAT, ED, ASM, LOAD, DDT, SUBMIT, XSUB, DUMP
- SYSGEN and PRTDEMO utilities
- System source code

**Game Disks**:
- Zork I, II, III (Infocom trilogy)
- 12 additional freeware text adventures
- Each has a `PLAY` command to start the game

**Development Tools**:
- BBC BASIC with example programs
- Forth-83 (public domain)
- BDS C 1.60 (first C compiler for CP/M)
- HI-TECH C 3.09 (ANSI C compiler)

### Printer Operations

#### FX-80 Printer

![A page printed on the emulated FX-80](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/paper.png)


The FX-80 dot matrix printer simulates printing onto fanfold paper with tractor holes.

**Key Features**:
- 9-pin print head
- Saves pages as PNG or PDF
- Supports all CP/M printer commands

**Available Commands**:
- **FF** - Form feed (new page)
- **PNG** - Download as PNG image
- **PRINT** - Print to physical printer or save as PDF
- **TEAR OFF** - Start new sheet (simulates tearing)

**Printing Commands**:
- `PRTDEMO` - Demonstrates printer capabilities
- `PIP LST:=FILE.TXT` - Print a file to the printer
- `^P` - Echo console output to printer

#### Printer Controls

**Setup**:
- **Terminal**: Choose VT100, VT52, or ADM-3A
- **Arrow Keys**: Match terminal type
- **Screen**: Choose phosphor color (green, amber, white)
- **Sound**: Toggle bell, drive, and printer sounds

**Paper Management**:
- **FF**: Form feed (advance to next sheet)
- **TEAR OFF**: Start fresh paper (simulates manual tearing)
- **PNG**: Save current page as PNG
- **PRINT**: Print or save as PDF

### Machine Management

#### Speed Control

Adjust CPU clock speed to balance performance and accuracy:

- **2 MHz**: Slower, more accurate timing
- **4 MHz**: Default speed
- **8 MHz**: Faster, less accurate timing
- **max**: Maximum speed (as fast as browser allows)

#### System Status

**LED Indicators**:
- **POWER**: System power
- **RUN**: CPU active (bright when working, dim when waiting)
- **A-D**: Drive activity (per-drive lights)
- **PRN**: Printer online

#### Snapshots

Save and restore machine state:

**Save Snapshot**:
- **SNAP** button: Saves current CPU, memory, screen, and all disks
- **SAVE SNAPSHOT** in SETUP: Same as SNAP
- Stores up to 12 snapshots
- Each shows timestamp and last screen line

**Restore Snapshot**:
- **RESTORE** command: Returns to saved state
- Works even in middle of program or game
- Printed paper remains as it was

**Auto-resume**:
- **Save when I leave, and resume there** (default)
- Automatic saves when window loses focus or page closes
- Saves every minute during machine operation
