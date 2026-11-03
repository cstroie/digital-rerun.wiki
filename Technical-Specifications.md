# Technical Specifications

### System Architecture

**CPU**: Z80 at 2, 4, 8, or max MHz
**Memory**: 64K RAM
  - CCP at E400h
  - BDOS at EC00h
  - BIOS at FA00h

**Drives**:
- **A-D**: 8" SSSD (77 tracks × 26 × 128-byte sectors)
- **I**: 4MB hard disk (z80pack geometry)

**I/O Ports** (z80pack standard):
- Port 0: Console status (0FFh when key waits)
- Port 1: Console data
- Port 2: Printer status (0FFh when on line)
- Port 3: Printer data
- Port 4: Paper tape reader
- Port 5: Paper tape punch
- Port 10: Drive select/status
- Port 20: Date/time latch (CP/M 3)

### Supported Formats

**Disk Formats**:
- **8" SSSD**: IBM 3740 single-sided, single-density
- **5¼" SSDD**: 200K (200 tracks × 1 × 512-byte sectors)
- **5¼" DSDD**: 400K (80 tracks × 2 × 512-byte sectors)
- **5¼" 1K**: 200K (80 tracks × 2 × 1K sectors)
- **Hard disk**: z80pack 4MB geometry

**Compatibility**:
- Raw disk images compatible with cpmtools and z80pack
- Supports: `ibm-3740`, `kpii`, `kpiv`, `osborne1`
