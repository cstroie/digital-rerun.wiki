# Changing the system, the 1980 way

The BIOS ([`system/bios.asm`](https://github.com/cstroie/digital-rerun/blob/main/system/bios.asm)) is 8080 code in the syntax of CP/M's own `ASM.COM`. Change it inside CP/M:

```
A>ED BIOS.ASM                 change it
A>SYSGEN                      source A, RETURN; destination RETURN (the image stays in memory)
A>SAVE 34 CPM64.COM
A>ASM BIOS
A>DDT CPM64.COM
-IBIOS.HEX
-R2580                        the BIOS runs at FA00h; in the image it sits at 1F80h
-G0
A>SYSGEN                      source RETURN (use memory), destination A
```

Then press RESET and your BIOS boots. In the SYSGEN image the loader sits at `0900h`, the CCP at `0980h`, the BDOS at `1180h` and the BIOS at `1F80h`, so the same recipe also swaps in another CCP or BDOS (ZCPR, ZSDOS …).

On the host, `node tools/build.js` assembles everything with [`js/asm8080.js`](https://github.com/cstroie/digital-rerun/blob/main/js/asm8080.js), a two-pass 8080 assembler that reads both the ASM.COM and the Macro Assembler AS dialects. It writes `system/cpm22.bin` (the system tracks), and `disks/cpm22.dsk`, then the shelf list.
