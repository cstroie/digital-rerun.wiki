# Drives and files

- **ADD FILES** (or dropping files on the DRIVES panel) copies them to the selected drive. Then press `^C`, so CP/M logs the disk in again.
- Click a file to download it. Text files (`.ASM`, `.TXT`, `.SUB` …) are converted between LF and CP/M's CR LF on the way in and out.
- Each drive has these buttons:
  - **LOAD** inserts a `.dsk` image of any of the formats. The two 200K formats share a size, so LOAD reads the directory to tell which it is;
  - **SAVE** downloads one;
  - An **AltairZ80** image (1,113,536 bytes: 254 tracks of 32 × 137-byte sectors) is no disk of this machine, so LOAD copies its files onto the disk in that drive, or onto a new blank disk (4 MB on I:, 400K on a floppy drive) if it is empty. Load it on I: when it holds more than a floppy does;
  - **NEW** asks for a label and a format, and inserts a blank disk (an 8" one is bootable);
  - **SYS** writes a system tracks image onto a disk.
- Disks are kept in the browser (IndexedDB), and they are still there tomorrow.
- **Paper tape.** LOAD TAPE puts a file from your device in the reader, and `PIP FILE.TXT=RDR:` reads it in. `PIP PUN:=FILE.TXT` punches a file, and SAVE TAPE downloads it, with PIP's leader nulls and closing `^Z` trimmed. Text gets CP/M's line ends on the way in and yours on the way out.
