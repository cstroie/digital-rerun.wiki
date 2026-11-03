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

Desktop View:
```
┌─────────────────────────────────────────────────────────────┐
│ DigitalRerun                                                │
│ ┌─────────────────────┐ ┌──────────────────────────────┐ │
│ │       Machine       │ │        Front Strip         │ │
│ │                     │ │   (lights, speed, clock)    │ │
│ │   ┌─────────────┐  │ │   ┌──────────────┐           │ │
│ │   │   screen   │  │ │    │   controls  │           │ │
│ │   │            │  │ │    │              │           │ │
│ │   │  CRT area  │  │ │    │   buttons    │           │ │
│ │   │            │  │ │    │              │           │ │
│ │   └─────────────┘  │ │    ┌──────────────┐           │ │
│ │                     │ │    │    tabs     │           │ │
│ │                     │ │    │  (DRIVES,   │           │ │
│ │                     │ │    │  SHELF,    │           │ │
│ │                     │ │    │  PRINTER, │           │ │
│ │                     │ │    │  SETUP,   │           │ │
│ │                     │ │    │  DEBUG)   │           │ │
│ │                     │ │    └──────────────┘           │ │
│ └─────────────────────┘ └──────────────────────────────┘ │
│                                                         │
│ Bottom strip: Panels change based on selected tab        │
└─────────────────────────────────────────────────────────────┘
```

Mobile View:
```
┌─────────────────────────────────────────────────────────────┐
│ DigitalRerun                                                │
│                                                             │
│   ┌─────────────────────┐                                   │
│   │        CRT          │                                   │
│   │     (80x24)         │                                   │
│   │                    │                                   │
│   │                    │                                   │
│   │                    │                                   │
│   └─────────────────────┘                                   │
│                                                             │
│   Key Row: Ctrl, ESC, TAB, Arrows, ^C                      │
│   ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐                           │
│   │Ctrl│ESC │TAB │ ← │ ↑ │ ↓ │ → │^C                       │
│   └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘                           │
│                                                             │
│   Panels: DRIVES, SHELF, PRINTER, PAPER, SETUP, DEBUG       │
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────┐           │
│   │   DRIVES    │ │   SHELF     │ │  PRINTER    │           │
│   │ (scrolls)  │ │ (scrolls)  │ │ (scrolls)  │           │
│   └─────────────┘ └─────────────┘ └─────────────┘           │
│                                                             │
│   Paper Tray (PAPER tab): Printed sheet preview             │
│   ┌─────────────────────────────────────────────────────┐ │
│   │                   Paper Preview                     │ │
│   │                                                     │ │
│   │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │ │
│   │  │   Sheet    │ │   Form     │ │  Controls  │       │ │
│   │  │   (lines) │ │  Feed     │ │  (PNG,     │       │ │
│   │  │           │ │  Tear      │ │  PRINT)   │       │ │
│   │  └─────────────┘ └─────────────┘ └─────────────┘       │ │
│   └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```
