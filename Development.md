# Development & Hacking

### Changing the BIOS

DigitalRerun allows you to modify the BIOS (Basic Input/Output System) using the same tools that existed in 1980:

```
A>ED BIOS.ASM                 # Edit the BIOS source code
A>SYSGEN                      # Source A, RETURN; destination RETURN
A>SAVE 34 CPM64.COM           # Save the compiled BIOS
A>ASM BIOS                    # Assemble the modified BIOS
A>DDT CPM64.COM               # Debug the compiled program
-IBIOS.HEX                    # Load into emulator at FA00h
-R2580                        # Run the BIOS
G0                            # Continue execution
A>SYSGEN                      # Source RETURN, destination A (install into machine)
```

**Modified BIOS loads at FA00h**, replacing the original emulated one.

### Building the System

The DigitalRerun system is built from source code using Node.js tools:

```
node tools/build.js              # Builds CP/M 2.2 system
node tools/build-cpm3.js          # Builds CP/M 3 disk
```

**Build Outputs**:
- `system/cpm22.bin`: System tracks (loader + CCP + BDOS + BIOS)
- `disks/cpm22.dsk`: Complete boot disk image
- `system/*.bin`: Compiled system components

### Test Suite

Run the complete test suite to verify system functionality:

```
node --test                    # All 87 tests
ZEX=1 node --test test/zex.test.js    # ZEXDOC tests
ZEX=all node --test --test-name-pattern=zexall test/zex.test.js    # ZEXALL tests (takes several minutes)
```

**Tests cover**:
- System boot and basic utilities (DIR, STAT, PIP, ASM, SYSGEN)
- Complete BIOS modification recipe
- All shelf disks (games, compilers, interpreters)
- Private shelf functionality
- Folder disk creation
- Snapshot save/restore
