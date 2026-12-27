<img src="docs/banner.jpg" alt="ArmyOfOne" width="100%">

**All-in-one fixes and mod manager for the Final Fantasy XIII trilogy (XIII,
XIII-2 and Lightning Returns) on Steam.**

[![Downloads](https://img.shields.io/github/downloads/KarpTheMagikarp/ArmyOfOne/total)](../../releases)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

<picture>
  <source media="(max-width: 768px)" srcset="docs/demo-mobile.avif">
  <img src="docs/demo.avif" alt="ArmyOfOne patching Final Fantasy XIII, from the start screen to all patches applied">
</picture>

Check out the full demo on YouTube!

<a href="https://www.youtube.com/watch?v=aKCYXz3vQlw"><img src="docs/video-thumb.jpg" alt="Play the ArmyOfOne demo video on YouTube"></a>

The Final Fantasy XIII trilogy on Steam unfortunately needs a pile of community
fixes before it runs the way it should, and setting them up usually means an
evening of guides, file copying and batch scripts. I wanted to fix this so it's
easier to get the games up and running, for newcomers and for anyone who just
wants to come back without the hassle. Enjoy!

## What you get

- The essential fixes, already set up for you, so you get smoother frame
  pacing and the memory fix the games need for XIII, XIII-2 and Lightning
  Returns, plus proper graphics options on XIII and XIII-2.
- Full drop-in mod support. Drop a mod right onto the window, even the big ones
  like the FF XIII HD Project or FF XIII-2 HD, and pick what you want. No
  command prompts, and it backs everything up first.
- Mouse support for Lightning Returns, since it shipped without any, plus my own
  engine fixes, so its noticeable stutter is gone.
- Sharper shadows and ambient occlusion for Lightning Returns, drawn in before
  the game's fog and glow, so it keeps its look and just stops looking flat.
  They come with its Fabula-Lous row, and Settings tunes or turns off either.
- Save Anywhere for XIII if you want it, so you can save from the pause menu
  while you're exploring and load right back where you were standing.
- Fixed audio for XIII-2, plus an optional visual preset I made for all three
  games.
- Other mods in one place. The ones I recommend have a button that opens their
  page and installs the download once it finishes, and you can drop anything
  else right onto the window.
- And everything comes back off, so if you remove a mod or undo everything, the
  game goes right back to how it was.

## Get started

1. Download `ArmyOfOne-windows.zip` from [Releases](../../releases/latest) and
   extract it.
2. Run `ArmyOfOne.exe`.
3. Pick a game and hit Apply, that's it!

You'll need Windows 10 or 11, 64-bit. The first time you open it, Windows will
probably show a SmartScreen warning since the app isn't code signed, just click
**More info** and then **Run anyway**. If your antivirus gets nervous or you
run into anything else on the first run, I put notes for that in
[docs/windows.md](docs/windows.md).

On Linux, see [Linux](#linux) below.

## Linux

This fork runs on Linux as an AppImage: the same app, with its own Python and
Qt inside, for the Steam versions of the games under Proton. You'll need a
64-bit system with glibc 2.34 or later (Ubuntu 22.04, Debian 12, Fedora 35 or
newer).

### Run it

1. Start each game once from Steam and close it, so Proton sets it up. XIII and
   XIII-2 may show Square Enix's launcher; press Play there once.
2. Get `ArmyOfOne-x86_64.AppImage`. There's no release with it yet, so
   [build it](#build-it) for now.
3. Allow it to run, with `chmod +x ArmyOfOne-x86_64.AppImage` or in the file's
   Properties > Permissions.
4. Open it, pick a game and hit Apply. There are no launch options to paste.

### Build it

It builds on any 64-bit Linux, and nothing gets installed on your system beyond
the tools in step 1.

1. Install Git, Python 3.9 or later, binutils and zstd:

   ```
   sudo pacman -S --needed git python binutils zstd      # Arch, CachyOS
   sudo apt install git python3 binutils zstd            # Ubuntu, Debian
   sudo dnf install git python3 binutils zstd            # Fedora
   ```

2. Clone this fork. The Linux version is on its own branch for now:

   ```
   git clone -b claude/project-thread-u1145o https://github.com/zaylman/ArmyOfOne-appimage.git
   cd ArmyOfOne-appimage
   ```

3. Build it:

   ```
   python3 tools/build_ui_manifest.py
   python3 tools/build_appimage.py
   ```

   The first build downloads Python, Qt and the AppImage tools into
   `build/appimage`, each checked against a pinned sha256, so it needs an
   internet connection and about 1.5 GB of free space. Add `--fast` to the second
   command for a quicker, slightly larger build to try out.

4. Run it:

   ```
   ./dist/ArmyOfOne-x86_64.AppImage
   ```

That one file, about 200 MB, is all you need to keep or copy to another PC. What
the build script does is in [docs/building.md](docs/building.md#the-appimage).

### What changed from Windows

| | Windows | Linux |
|---|---|---|
| The window | Edge WebView2 | Qt WebEngine, inside the AppImage |
| Packaging | PyInstaller, a zipped folder | one AppImage file |
| Finding the games | Steam's registry entry | Steam's own folders, Flatpak included |
| 4GB patch | applied to the exe | left off, Proton already gives the games that memory |
| A mod's DLLs beside the exe | load by themselves | the app sets the override in that game's Proton prefix, and Revert removes it |
| Fabula-Lous Shader | uses Windows' shader compiler | uses a copy of Microsoft's from the game's own prefix, since Wine's can't build it |
| Mods with their own Windows programs | run directly | run through Wine, in a prefix of the app's own |
| Nexus download links | registry entry | a `.desktop` entry, unless another mod manager has them |

### What's been tested

On CachyOS (KDE, NVIDIA) with Proton Experimental, all three games start with
NovaFix, ArmyOfOne's add-ons and the Fabula-Lous Shader loaded, and Revert
takes them back off. The app also opens on a bare Ubuntu 22.04.

Not tested yet: playing past the opening screens, the big HD packs, a Nexus
download from start to finish, Steam Deck, the Flatpak Steam, and AMD or Intel
graphics.

The details, and what to try if it won't start, are in
[docs/linux.md](docs/linux.md).

## Something broke?

Sorry about that! Open an issue and attach the log for whatever broke, and I'll
take a look when I can:

- The patcher: `%LOCALAPPDATA%\FFXIIITrilogyPatcher\patcher.log`, or
  `~/.local/share/FFXIIITrilogyPatcher/patcher.log` on Linux
- NovaFix: `NovaFix.log` next to the game's exe (XIII: `white_data\prog\win\bin`, XIII-2: `alba_data\prog\win\bin`, LR: the game's main folder)
- ArmyOfOne's own add-ons (Save Anywhere, XIII-2's audio fix, LR's mouse, shadows and engine fixes): each one's `.log` in its folder under `addons` next to NovaFix (like `addons\lr-engine-fixes`)

The patcher's log already hides your Windows user name and Nexus details, but
give any log a quick skim before posting it since issues are public.

It helps a ton if you tell me what you clicked right before it broke too. And
if you just want everything undone, open **More** and hit **Back to vanilla**.
It takes off everything ArmyOfOne installed and moves any other mods sitting
next to the game's exe into an `ArmyOfOne backup` folder in your game folder, so
nothing gets lost and you can move one back whenever. Mods packed into the
game's files by hand stay put, Verify in Steam undoes those. The old
`ArmyOfOne.exe ffxiii --revert` still works too, it just leaves your other mods
where they are.

## Under the hood

For anyone curious about how it all works:

- It's a Python app with a web UI (pywebview), packaged with PyInstaller on
  Windows and as an AppImage on Linux
- Native C++ add-ons hook into the games directly for Lightning Returns' mouse
  support, stutter fixes, shadows and ambient occlusion, Save Anywhere, XIII-2's
  audio fix, and a DLL shim that lets XIII's memory fix get past its DRM check
- It reads and writes the games' packed archive format itself, and every change
  gets journalled so it can be undone byte for byte
- Mods that come with their own `.bat` installers get run through the patcher's
  own interpreter against a read-only view of the game, so a broken script can't
  mess up your install. Any programs the script calls still run on your PC like
  normal though, so stick to mods from places you trust
- Automated tests that run on every push

If you want to build it yourself or dig into how each part works, start with
[docs/building.md](docs/building.md) and the rest of [docs/](docs).

## Credits

A huge thank you to Kartin8 for [NovaFix](https://github.com/Kartin8/FF13NovaFix),
the core fix this whole patcher is built around, and for letting me ship it
with ArmyOfOne.

Also included:

- ReShade by crosire, plus the SMAA, LumaSharpen, Curves and Vibrance shaders
  from CeeJay.dk's [SweetFX](https://github.com/CeeJayDK/SweetFX)
- The archive cipher is a port of Surihix's
  [WhiteCryptTool](https://github.com/Surihix/WhiteCryptTool), and the archive
  layout comes from his [WhiteBinTools](https://github.com/Surihix/WhiteBinTools),
  so a big thanks to him too

Thanks to dendonflo as well! ArmyOfOne works alongside his Savior's Patch and
HD Fonts and GUI if you install them yourself. Some people prefer
[Savior's Patch](https://www.nexusmods.com/lightningreturnsfinalfantasy13/mods/36)
for Lightning Returns since it packs in a lot more, like softer shadows, denser
crowds and a ton of extra graphics options, so if that's you, just drop it into
the Mods tab and ArmyOfOne will let it handle anything it already covers.

The licences, and the tools whose behaviour the patcher reimplements, are all in
[docs/credits.md](docs/credits.md). ArmyOfOne isn't affiliated with Square Enix.

ArmyOfOne, Copyright (C) 2026 Cody Le ([KarpTheMagikarp](https://github.com/KarpTheMagikarp)).
Licensed under [GPL-3.0](LICENSE).
 
Thanks for checking it out!
