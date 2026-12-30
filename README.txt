POSTAL 2 - NEW NINTENDO 3DS (beta, build 35)
Port by Taifuoguru

An unofficial, free port made by a fan. It is not made or supported by Running With Scissors or Nintendo.
For the New 3DS, New 3DS XL and New 2DS XL only, with custom firmware. It does not run on the old 3DS/2DS.
Apart from the picture and the short voice line of the HOME menu, this package contains NO game files. You need your own copy of
POSTAL 2 (for example from Steam) on a PC.

WHAT IS IN IT
- The week from Monday to Friday, and Apocalypse Weekend (Saturday and Sunday).
- Both screens: map, items, weapon and cheats on the lower one; a live map while you walk.
- Stereoscopic 3D with the console's slider. Every picture is drawn twice then, so the frame rate drops.
- Physics and drawing on cores of their own, up to 178 MB of memory (CIA started from the HOME menu).
- The game notices the language of your files. Your own words: lines "English=Translation" in
  System/3DS-Text-<code>.txt.
- Weapon vending machines made for the touch screen: push the list with your finger, tap to choose,
  tap twice to buy.
- Cheats with pages for days and places, and an FPS counter.

ONLY IN THIS PORT
- A 3DS to throw. You carry it from the start, and more of them turn up in three places around town.
- A secret second weapon, hidden somewhere on the map.
- One more Easter egg waits in town. SAVE before you shoot around in the police station:
  the game can send you back to the first day.

INSTALLING
1. Start PREPARE-SD.exe on your PC. It is a window with two folders:
   - your POSTAL 2. It finds a Steam or GOG copy itself, or you choose the folder with "Browse...".
   - where the finished files go: the SD card of the console, or any folder on the PC.
2. Press "Prepare the files" and wait until it says "Finished". It copies the game's files and prepares
   the textures. About 3-4 GB have to be free. It removes nothing. If it is interrupted, start it
   again: it goes on where it stopped.
3. If you chose a folder on the PC, send the "3ds" folder in it to the root of the SD card, by card
   reader or by FTP. The game has to be closed. Delete an old 3ds/postal2/TexCache on the card first.
4. Put postal2.cia on the card and install it with FBI. (When it lies beside PREPARE-SD.exe, the program
   puts it with the finished files.) For the Homebrew Launcher there is postal2.3dsx.
5. Sound needs the console's DSP file (sdmc:/3ds/dspfirm.cdc). If you do not have it,
   run the "DSP1" application once. Without it the game is silent.

A new version of the port: only the new postal2.cia is needed, unless its notes say otherwise.
Windows may warn about PREPARE-SD.exe because it is not signed: "More info", then "Run anyway".


BUTTONS
Circle Pad  Walk              C-Stick     Look
ZR          Fire              ZL          Second fire
R           Next weapon       L           Weapon before
A           Jump              X           Use item
B           Zipper            Y           Hands / weapon
Left/right  Choose item       Up          Kick
Down        Crouch / stand    SELECT      Map
START       Pause
SELECT, B, A or START closes the map, the newspaper and the statistics.
This is how the PC version sets up a gamepad (the triggers are ZR and ZL). A small push
of the Circle Pad walks slowly. R and L open the game's weapon list and the fire button takes the
chosen weapon. Touching the weapon's picture on the lower screen
reloads; the other buttons there can be touched as well.
With the sniper rifle ZL opens and closes the scope; R and L then zoom in and out.

CHEATS AND FPS COUNTER
Touch "Cheats" on the lower screen while playing: god mode, all weapons, ammo, health,
armor, lose the police, money, fly, walls off, fast run, moon jump, slow motion, head
shots, ghost town. The FPS counter is switched on and off there as well.

SETTINGS
Pause > Options > Controls has a layout with fire on R, the older layout ("Classic"),
look speed, inverted look and walking with the C-Stick.
"Drawing" on the same page: "Smooth" is the most fluent, "Plain" leaves out the pictures in
between, "One core" runs the game and the drawing on one core (slow). Try them in this order if
the picture misbehaves; it counts from the next map on.

FILES (sdmc:/3ds/postal2)
Saves                     Saved games
System/3DS-Settings.ini   Settings (delete it for the defaults)
postal2-boot.log          Look here when something goes wrong

A save is written to the card while the game goes on (a few seconds). Do not switch the
console off during that time; leaving the game normally completes the save.

TIPS
- Some loading screens take long. The game also saves during that time, so do not switch the
  console off; just wait.
- If the frame rate drops very low, pause the game with START and resume it. That often brings
  it back up.

KNOWN GAPS
- The frame rate drops in crowded places; the first few seconds in a map are slow.
- Travelling between maps still takes time. The first visit to a map is slower than later
  ones: the game then writes small files to TexCache that speed up the next visits.
- People who come into view for the first time can appear a moment late, while their
  textures are read.
- People far away are drawn with less detail.
- Music needs the game's Music folder (.ogg files) on the card.
- The "Paradise Lost" expansion is not supported.
- This is a beta: Monday and Tuesday were played through on a real console; the days after that were
  only tested map by map and by automatic runs on a PC. Save often.

REPORTING A PROBLEM
Say where it happened and add sdmc:/3ds/postal2/postal2-boot.log.
Do not pass on the TexCache folder: it is made from the textures of the game.

THANKS
- p2HookedDev, whose open source work (MIT, see LICENSE.txt) this port is built on.
- Running With Scissors for POSTAL 2. All rights in the game stay with them.
- devkitPro, libctru and citro3d.
- The makers of the libraries in THIRD-PARTY-LICENSES.txt, above all rapier3d and parry3d.
