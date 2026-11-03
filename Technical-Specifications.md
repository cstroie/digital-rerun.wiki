# Technical specifications

| | |
|---|---|
| CPU | Z80, at 2, 4 or 8 MHz or as fast as the browser goes. It costs nothing while CP/M waits for a key. It passes all of ZEXDOC and 66 of the 67 ZEXALL tests. The one left checks the undocumented X and Y flags of `BIT n,(HL)`, which a real Z80 takes from its hidden MEMPTR register; no CP/M program depends on them |
| Memory | 64K RAM. CP/M 2.2: CCP at `E400h`, BDOS at `EC00h`, BIOS at `FA00h`. CP/M 3 (non-banked): about 53K for programs, the system at the top of memory |
| Systems | CP/M 2.2 boots from the system disk in A: (the default). CP/M 3 (CP/M Plus) boots from its own disk on the shelf, with a BIOS, a loader and a boot sector written for this machine ([CP/M 3 notes](https://github.com/cstroie/digital-rerun/blob/main/docs/cpm3.md)) |
| A: to D: | 8" single-sided, single-density: 77 tracks of 26 × 128-byte sectors, skew 6, 2 system tracks, 241K (boots). Also three 5¼" double-density data formats: SSDD 200K and DSDD 400K with 512-byte sectors, and SSDD 200K with 1K sectors. All are raw images, compatible with cpmtools (`ibm-3740`, `kpii`, `kpiv`, `osborne1`: the Kaypro II, Kaypro 4 and Osborne 1 formats) and z80pack |
| I: | 4 MB hard disk, z80pack geometry |
| Console | VT100 (subset), VT52 or ADM-3A, chosen in SETUP; exactly 80 × 24 at any window size, green, amber or white phosphor; WordStar, VT100 or ADM-3A arrow keys. Typing reaches the machine wherever the focus is on the page (except form fields) |
| Printer | FX-80 compatible, on `LST:` |
| Lights | POWER, RUN (bright while working, dim while waiting), one per drive, PRN |

At reset, the "boot ROM" loads sector 1 of track 0 into `0000h` and jumps there. That sector is [`system/boot.asm`](https://github.com/cstroie/digital-rerun/blob/main/system/boot.asm), which reads CCP, BDOS and BIOS from the system tracks and starts the BIOS. Nothing about CP/M is built into the emulator: the system is whatever the boot disk holds. That includes CP/M 3, a bootable disk of the public shelf ([docs/cpm3.md](https://github.com/cstroie/digital-rerun/blob/main/docs/cpm3.md)).

The I/O ports follow z80pack for the disk controller:

| Port | In | Out |
|---|---|---|
| 0 | console status: `0FFh` when a key waits | |
| 1 | console data | console data |
| 2 | printer status: `0FFh` when on line | |
| 3 | | printer data |
| 4 | paper tape reader: the next byte, `1Ah` when the tape has run out | |
| 5 | | paper tape punch |
| 10 | `0FFh` when the drive holds a disk | drive |
| 11, 12, 17 | | track; sector (low, high) |
| 15, 16 | | DMA address (low, high) |
| 13 | | command: 0 read, 1 write |
| 14 | status of the last command (0 = ok) | |
| 18 | the format of the disk in the selected drive (0 8", 1–3 the 5¼" ones, 4 hard disk) | |
| 20 | the next byte of the latched date and time record (`0FFh` before a latch) | latch the date and time and rewind the record ([docs/cpm3.md](https://github.com/cstroie/digital-rerun/blob/main/docs/cpm3.md)) |
