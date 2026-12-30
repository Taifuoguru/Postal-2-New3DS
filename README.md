# POSTAL 2 for New Nintendo 3DS

![The trailer, on a real New 3DS](images/trailer.png)

An unofficial, free fan port of **POSTAL 2** for the **New 3DS, New 3DS XL and New 2DS XL**. It is not made or supported by Running With Scissors or Nintendo.

> **You need your own copy of POSTAL 2** (for example from Steam) and a console with custom firmware. Apart from the picture and the short voice line of the HOME menu, no game files are included. It does not run on the old 3DS/2DS.

| ![Throwing a 3DS](images/throwable-3ds.png) | ![Inside a building](images/indoors.png) |
|---|---|
| ![Health, weapon, item and errands on the lower screen](images/status.png) | ![The page of cheats](images/cheats.png) |

*Photos of a real New 3DS.*

## Features
**The game**
- The whole week from Monday to Friday, and Apocalypse Weekend
- Stereoscopic 3D with the slider of the console
- Aiming by turning the console (gyro), next to the C-Stick
- Ragdolls, reflections, moving water, and the lamps and the sun of the levels on people and weapons
- Uses the extra cores and up to 178 MB of memory of the New 3DS (start the CIA from the HOME menu)
- Bodies and blood are cleared away in long fights, so the memory does not fill up
- English, Turkish, German, French, Spanish and Italian menus of the port. It follows the language of your own game files

**The lower screen**
- **Status:** health, body armor, errands of the day, weapon and item. Touch the arrows to change them, touch the weapon to reload
- **Map:** a live map that moves with you while you walk, with zoom and your errands
- **Actions:** get down, middle finger, quick heal, drop weapon, drop item, suicide, quick save, quick load
- **Cheats:** god mode, all weapons, full ammo, full health, body armor, lose police, money, fly, walls off, fast run, moon jump, slow motion, head shots, ghost town
- **Days and Places:** two more pages of the cheats that take you to any day of the week or to 38 places
- **FPS counter**, switched on and off on the page of cheats
- **Weapon vending machines** made for touch: push the list, tap to choose, tap twice to buy

![The live map and a weapon vending machine on the lower screen](images/lower-screen.png)

*The lower screen: the live map, and a weapon vending machine. Drawn on a PC by the code of the port.*

## Only in this port
- **A 3DS you can throw.** You carry it from the start, and more of them turn up in three places around town.
- **A secret second weapon**, hidden somewhere on the map. Finding it is up to you.
- **One more Easter egg** waits in town. Save your game before you shoot around in the police station!

## Installing
Download **`PREPARE-SD.exe`** and **`postal2.cia`** from the [Releases](https://github.com/Taifuoguru/Postal-2-New3DS/releases) page.
1. Start `PREPARE-SD.exe` on your PC. It finds your Steam or GOG copy of the game (or you choose its folder), and you choose where the files go: the SD card, or a folder on the PC.
2. Press **Prepare the files** and wait for "Finished" (3-4 GB free space needed).
   ![The window of PREPARE-SD.exe](images/prepare-sd.png)
3. If you chose a folder, send the `3ds` folder in it to the root of the SD card, by card reader or FTP.
4. Install `postal2.cia` with FBI.
5. No sound? Run the DSP1 application once.

Windows may warn about the program because it is not signed: "More info", then "Run anyway".
`postal2-New3DS-beta-v35.zip` has everything together: both files, the Homebrew Launcher version, `README.txt` and the licences.

## Settings
Pause > Options > Controls has a page made for the console:

| Setting | What it does |
|---|---|
| Buttons | Gamepad (fire on ZR), gamepad with fire on R, or Classic |
| Look speed | 1 to 10 |
| Invert up / down | Turns looking up and down around |
| Walk with | Circle Pad or C-Stick |
| Show frame rate | The FPS counter |
| Drawing | Smooth (most fluent), Plain, or One core (slow, only if the picture misbehaves) |
| Reflections | On or off |
| Brightness | -4 to +6 |
| Aim by turning | Off, on, or on and inverted |
| Language | The six languages above |

## Buttons
| Button | Action | Button | Action |
|---|---|---|---|
| Circle Pad | Walk | C-Stick | Look |
| ZR | Fire | ZL | Second fire |
| R | Next weapon | L | Weapon before |
| A | Jump | X | Use item |
| B | Zipper | Y | Hands / weapon |
| D-Pad left, right | Choose item | D-Pad up | Kick |
| D-Pad down | Crouch / stand | SELECT, START | Map, pause |

More about them in [`README.txt`](README.txt).

## Tips
- Some loading screens take long. The game also saves during that time, so do not switch the console off; just wait.
- If the frame rate drops very low, pause the game with START and resume it. That often brings it back up.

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
