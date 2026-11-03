# Advanced Features

![Zork I running in DigitalRerun](https://raw.githubusercontent.com/cstroie/digital-rerun/main/docs/zork.png)

### Phone/Mobile Interface

DigitalRerun is optimized for mobile devices:

**Special Features**:
- **Key Row**: Adds missing keys (CTRL, ESC, TAB, arrows, ^C)
- **ADD FILES**: Replaces drag-and-drop for mobile
- **Paper Tab**: Separate interface for printed pages
- **Readable 80 columns**: Optimized for mobile screens

**PASTE Feature**:
The PASTE command types clipboard content at careful typist speed, waiting for program responses to prevent data loss, even in programs that read keyboard ahead.

### Private Shelf

Create your own software catalog on your web server:

**Purpose**:
- Store software you own but may not share (commercial, proprietary)
- Share collections across multiple devices
- Large collections too big for browser storage

**Setup**:
1. Build catalog: `node tools/private-shelf.js <folder> <out> [--category=Infocom]`
2. Serve with CORS and token: `node tools/private-serve.js <out> --port=8099 --token=secret`
3. Connect in app: SHELF tab → Private shelf → Enter catalog URL and token

**Catalog Format**:
- Z-machine story files (.z1-.z8, .dat) become game disks
- Folders under `disks/` become disks via FROM FOLDER
- Optional `titles.json` for custom disk names and descriptions
- Built on insertion, never cached by service worker

### Snapshot System

DigitalRerun provides comprehensive state management:

**Automatic Snapshots**:
- Saves when page is hidden or closed
- Saves when window loses focus
- Saves every minute during operation
- Stores CPU, memory, screen, printer head, and all disk copies

**Manual Snapshots**:
- **SNAP** (next to RESET) or **SAVE SNAPSHOT** (SETUP)
- Stores up to 12 snapshots
- Each shows timestamp and last screen line
- Restore with **RESTORE** command

**Snapshot Properties**:
- **Complete state**: CPU registers, memory, screen, printer head
- **Disk preservation**: Exact copies of all disks (not just file system)
- **Restore reliability**: Memory and disks always agree
- **Paper persistence**: Printed paper state preserved separately

### Audio Features

DigitalRerun includes synthesized sound for authentic experience:

**Sound Categories**:
- **Bell**: Keyboard notification sounds
- **Drives**: Head movement and loading sounds
- **Printer**: Print head striking and paper feed sounds

**Sound Control**:
- **Sound toggle**: SETUP panel (default: enabled)
- **Volume**: Browser audio controls
- **Pause**: Sound stops when CPU is paused
- **Speed relationship**: Sound tempo matches CPU clock speed

### Service Worker & Offline

Progressive Web App features for offline use:

**Installation**:
- **INSTALL** button in SETUP panel
- Works on desktop and mobile
- iPhone/iPad: Share → Add to Home Screen

**Offline Capabilities**:
- **All disks cached**: Works without internet after first visit
- **Machine state preserved**: Snapshots stored locally
- **Version management**: New versions download in background
- **Cache management**: Manual cache clearing available

**Update Process**:
1. New version downloads in background
2. Banner appears with version name
3. **RELOAD** button updates with disk save confirmation
4. Old cache removed after new version takes over
