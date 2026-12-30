# POSTAL 2 for New Nintendo 3DS

An unofficial, free fan port of **POSTAL 2** for the **New 3DS, New 3DS XL and New 2DS XL**. It is not made or supported by Running With Scissors or Nintendo.

> **You need your own copy of POSTAL 2** (for example from Steam) and a console with custom firmware. Apart from the picture and the short voice line of the HOME menu, no game files are included. It does not run on the old 3DS/2DS.

## What works
- Monday to Friday, and Apocalypse Weekend
- Map, items, weapons and cheats on the lower screen, with a live map while you walk
- Weapon vending machines made for touch: push the list, tap to choose, tap twice to buy
- Bodies and blood are cleared away in long fights, so the memory does not fill up
- Stereoscopic 3D with the slider
- Uses the extra cores and up to 178 MB of memory of the New 3DS (start the CIA from the HOME menu)
- Follows the language of your own game files

## Only in this port
- A 3DS you can throw
- The Slayer, a giant iron sword hidden in the West mall
- A bust of Atatürk in the police station. Careful: the third hit on it sends the game back to the first day. Save first!

## Installing
Download **`PREPARE-SD.exe`** and **`postal2.cia`** from the [Releases](https://github.com/Taifuoguru/Postal-2-New3DS/releases) page.
1. Start `PREPARE-SD.exe` on your PC. It finds your Steam or GOG copy of the game (or you choose its folder), and you choose where the files go: the SD card, or a folder on the PC.
2. Press **Prepare the files** and wait for "Finished" (3-4 GB free space needed).
3. If you chose a folder, send the `3ds` folder in it to the root of the SD card, by card reader or FTP.
4. Install `postal2.cia` with FBI.
5. No sound? Run the DSP1 application once.

Windows may warn about the program because it is not signed: "More info", then "Run anyway".
`postal2-New3DS-beta-v35.zip` has everything together: both files, the Homebrew Launcher version, `README.txt`, Turkish instructions (`OKU-BENI.txt`) and the licences.

## Buttons and settings
See [`README.txt`](README.txt) (English) or [`OKU-BENI.txt`](OKU-BENI.txt) (Türkçe).

## Known gaps (this is a beta)
- The frame rate drops in fights and crowded places, and more with 3D on
- Loading between maps takes time, most of all on the first visit
- Monday, Tuesday and parts of the weekend were played on a real console. The rest was only tested by automatic runs on a PC, so save often
- *Paradise Lost* is not supported

## Reporting a problem
Say where it happened and attach `sdmc:/3ds/postal2/postal2-boot.log`. Please do not share the `TexCache` folder: it is made from the game's textures.

## Thanks
p2HookedDev, whose open source work (MIT) this port is built on; Running With Scissors for POSTAL 2, all rights in the game stay with them; devkitPro, libctru and citro3d.

## Licence
[MIT](LICENSE). The licences of the libraries are in [`THIRD-PARTY-LICENSES.txt`](THIRD-PARTY-LICENSES.txt). This repository holds the releases and their instructions.
