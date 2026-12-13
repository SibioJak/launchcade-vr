# LaunchCade VR

Play arcade games in VR, on a full-size cabinet in a neon hall. Its
lights, lasers and floor react to the game's picture and sound.

LaunchCade VR runs the games with FinalBurn Neo. It includes no games:
you bring your own FinalBurn Neo ROM set.

## What you need

- A Windows 10 or 11 PC that can run PC VR.
- A PC VR headset, connected through Virtual Desktop, Quest Link / Air
  Link, or SteamVR. Made and tested on Quest 3 through Virtual Desktop.
- Your own ROMs as FinalBurn Neo zips.
- Optional: a gamepad. The Quest controllers work as a pad, a light gun,
  a trackball or a steering wheel, depending on the game.
- Optional: an art pack (flyers, snaps, marquees as PNGs named by set).
- Optional: a RetroAchievements account, for achievements and community
  scores.

## Install

1. Download `LaunchCade_VR_Setup_<version>.exe` from
   [Releases](https://github.com/SibioJak/launchcade-vr/releases/latest).
2. Run it at your desk. You don't need the headset for this.
3. Start LaunchCade VR. The setup window opens on the PC screen:
   - choose your ROM folder (it checks every zip and tells you which
     games are ready);
   - choose your art folder, if you have one;
   - log in to RetroAchievements, if you want to;
   - check your controllers.
4. Press **Enter VR**. If the headset isn't connected yet, the PC screen
   says "Put on your headset". Connect it, and the arcade opens in the
   headset by itself within a few seconds.

You can reopen setup any time from the **CAB > SETUP** tile in the headset.
The HELP tile lists every control.

## Updates

LaunchCade VR checks for a new version each time it starts. When one is
out, an **UPDATE** tile appears in the CAB menu and setup shows a banner.
Either one opens the download page. Install the new version over the old
one. Your settings, scores and favourites stay.

## Problems and ideas

Open an [issue](https://github.com/SibioJak/launchcade-vr/issues). Say
which game (its set name), which headset and how you connect it.

## Credits

- Emulation: FinalBurn Neo (https://github.com/finalburnneo/FBNeo) by the
  FBNeo team. Its licence allows non-commercial use only, so LaunchCade VR
  is free.
- Engine: Godot Engine (MIT).
- Achievements: RetroAchievements, through rcheevos (MIT).
- High scores: hiscore.dat (MAME / FBNeo hiscore data), and hi2txt by
  Greatstone.
- "Drift steering wheel" by subishi
  (https://sketchfab.com/3d-models/drift-steering-wheel-a01b702211bd48038eb30b11be5dd596),
  CC BY 4.0 (http://creativecommons.org/licenses/by/4.0/). Changed:
  parts joined, turned and scaled.
- Gun models from "Sci-fi - Low Poly - Guns" (CC0 1.0).
