# Troubleshooting

**The app stays blank or won't start.** The first visit needs the network; after that the app works offline. Reload with the network up, or clear the site's data and reload. Try another browser.

**The console doesn't react to the keyboard.** Click the screen. Typing goes to the machine wherever the focus is, except in form fields, so click outside a field or button.

**The new disk or file isn't there.** CP/M must log the disk in again: press `^C` at the prompt.

**Nothing prints.** Check that the PRINTER tab shows **ON LINE** (click it if it says OFF LINE). `PRTDEMO` prints a test page; PAPER opens the sheets. There is no cable to check: the printer is part of the page.

**Loading a disk image fails.** LOAD takes a `.dsk` image in one of the formats of [[Drives and Files|Drives-and-Files]]. An AltairZ80 image is no disk of this machine, so LOAD copies its files onto the disk in that drive, or onto a new blank disk if it is empty.

**A game doesn't start.** Put the game disk in a drive from the SHELF tab, press `^C`, switch to that drive (`D:`) and type `PLAY`.

**I lost my place.** With *Save when I leave, and resume there* on in SETUP the next visit continues where you left off. See [[Snapshots]].

**An old version shows after an update.** SETUP has CHECK FOR UPDATES; a banner offers RELOAD when a new version is ready.

More help: [issues on GitHub](https://github.com/cstroie/digital-rerun/issues).
