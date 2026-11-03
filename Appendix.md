# Appendix

### Command Reference

**Essential CP/M Commands**:
```
DIR                 List files on current drive
STAT B:             Show disk status for drive B:
PIP A:*.COM B:      Copy all .COM files from A: to B:
A>                  Prompt shows current drive (A:)
D>                  Switch to drive D:
PLAY                Start game on current disk
SAVE name.ext       Save current state to file
RESTORE name.ext    Restore saved state from file
```

**Control Sequences**:
- `^C`: Warm start (reset)
- `^S`: Pause execution
- `^P`: Printer echo
- `^X`: Cancel line entry
- `Tab`: Switch terminal type

### Screen Layout

**Desktop.** The console is on the left. On the right are the status lights, the speed and control buttons, and the tabs (DRIVES, SHELF, PRINTER, SETUP, DEBUG) with the panel of the selected tab below them.

![The desktop layout](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/main.png)

**Phone.** Everything stacks in one column: the console, a row of the keys a phone keyboard lacks (CTRL, ESC, TAB, the arrows, ^C), the status lights and buttons, then the tabs and the selected panel.

![The phone layout](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/mobile.png)

**Paper.** The PAPER button (or tab) opens the printed sheets, with FF, TEAR OFF, PNG and PRINT.

![The paper view](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/paper.png)
