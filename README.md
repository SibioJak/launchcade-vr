# LaunchCade VR

# ⬇️ [DOWNLOAD LAUNCHCADE VR](https://github.com/SibioJak/launchcade-vr/releases/download/v1.0.0/LaunchCade_VR_Setup_1.0.0.exe)

**That link always gets you the latest version**: one file,
`LaunchCade VR Setup`. Run it and you're installing. (Windows will
stop it once because it isn't code-signed: **More info → Run
anyway**.)

Arcade games in VR. Put the headset on and you're standing at a
full-size arcade cabinet in a neon hall. Its lights, lasers and floor
react to every hit and explosion in the game you're playing.

LaunchCade VR plays the games with FinalBurn Neo. It includes no games:
you bring your own FinalBurn Neo ROM set.

<p align="center">
  <img src="media/shmups-shelf.jpg" width="100%" alt="The cab in its hall: the SHMUPS shelf on the screen, Deathsmiles MegaBlack Label's flyer and snap beside it">
</p>
<p align="center">
  <img src="media/tate-dodonpachi.jpg" width="49%" alt="DoDonPachi Dai-Fukkatsu Black Label on the monitor turned to tate, its RetroAchievements leaderboard on the cab">
  <img src="media/deathsmiles.jpg" width="49%" alt="Deathsmiles MegaBlack Label being played, lasers across the hall">
  <img src="media/light-gun.jpg" width="49%" alt="Alien 3: The Gun with a light gun in hand">
  <img src="media/wheel-outrun.jpg" width="49%" alt="Out Run with the steering wheel on the deck">
</p>

## What it does

- **The cabinet**: a full-size cab with a lit marquee, a working stick
  and buttons that move with yours, and side art panels. The monitor
  turns on its side for vertical games, and you can set its size and
  distance.
- **A show that plays along**: the cab's light strips, the hall's neon,
  a laser show and the floor take their colours from the game's picture
  and pulse with its sound. Big moments light everything at once.
- **Your whole collection, sorted**: favourites, recently and most
  played, never played, shuffle, the greatest games, hidden gems,
  genres, eras and makers. Each game's other versions (regions,
  revisions) sit one button away.
- **Flyers, snaps and marquees**: with an art pack, each game's flyer
  and screenshot stand beside the screen. Look at one and it comes
  closer. Without art, the marquee becomes a neon name sign.
- **Play it the way the cabinet did**: in light-gun games, a gun in
  each hand. Trackball games get a trackball. Driving games get a
  steering wheel you grab, with the triggers as pedals. Or use a
  gamepad, or the Quest controllers as one.
- **Per-game tuning**: button layouts, autofire and run-ahead, saved
  for each game.
- **High scores**: the machine's own high-score table and your best
  are on the cabinet's displays.
- **RetroAchievements**: log in and earn achievements as you play, with
  the game's community leaderboard (top 5 and your rank) on the cab.
- **Setup at your desk**: choose your folders on the PC screen with the
  headset off. LaunchCade checks every ROM and tells you what's ready
  and what isn't. Press Enter VR, put the headset on, and the arcade
  opens by itself.
- **Updates**: LaunchCade checks this page's `version.json` when it
  starts, and tells you (in VR and in setup) when a newer version is out.

## What you need

- A Windows 10 or 11 PC that can run PC VR.
- A PC VR headset, connected through Virtual Desktop, Quest Link / Air
  Link, or SteamVR. Developed and tested on Quest 3 over Virtual
  Desktop.
- Your own ROMs as FinalBurn Neo zips. LaunchCade VR 1.0.0 ships
  **FinalBurn Neo v1.0.0.03 (December 2026)**, so a set made for that
  version matches best. Most zips from nearby versions work too; setup
  checks every zip and lists any that won't start, and why.
- Optional: a gamepad, an art pack (Flyers, Snap and Marquees folders
  of PNGs named by game), a RetroAchievements account.

## Download

The big link at the top of this page. It installs for your Windows
user only (no admin prompt), and when it finishes it opens setup on
your PC screen. You can reopen setup any time from the **CAB > SETUP**
tile in VR, and **CAB > HELP** lists every control.

Installing a newer version over the old one keeps your settings,
scores and favourites.

To check your download is the real one: the installer's SHA-256 is
`0786f4cb4e64e1fcb624b74cbdb6200dcde28e991d1ba3c63c2b4f2ed5b0cc35`
(also shown on the release page). In PowerShell:
`Get-FileHash .\LaunchCade_VR_Setup_1.0.0.exe`.
<!-- VIRUSTOTAL: after uploading the installer at virustotal.com, add:
[VirusTotal scan](https://www.virustotal.com/gui/file/0786f4cb4e64e1fcb624b74cbdb6200dcde28e991d1ba3c63c2b4f2ed5b0cc35)
-->

## Bugs and feedback

Found something broken, or something that confused you? Open an
issue here: https://github.com/SibioJak/launchcade-vr/issues
(**New issue**, then **Bug report** or **Idea**: a short form asks for
what helps).
That's the fastest way to reach the developer, and it keeps every
report in one place.

What helps most:
- the game's name (or its zip name, like `sf2.zip`);
- your headset and how it's connected;
- a sentence about what you were doing when it happened, and a
  screenshot if you can;
- the log file: `%APPDATA%\Godot\app_userdata\LaunchCade VR\logs\godot.log`
  (paste that path into the File Explorer address bar).

A game that won't start is often a zip from a different romset
version: setup's ROM page lists those, and why.

## Notes

LaunchCade VR is a one-person project, and free. FinalBurn Neo's licence
doesn't allow selling it or asking for donations, so there's no
paid version and no tip jar. The source code lives in a private repo;
this repo is the public home for releases and the update feed.

## Credits

- Emulation: FinalBurn Neo (https://github.com/finalburnneo/FBNeo) by the
  FBNeo team.
- Engine: Godot Engine (MIT).
- Achievements: RetroAchievements, through rcheevos (MIT).
- High scores: hiscore.dat (MAME / FBNeo hiscore data), and hi2txt by
  Greatstone.
- "Drift steering wheel" by subishi
  (https://sketchfab.com/3d-models/drift-steering-wheel-a01b702211bd48038eb30b11be5dd596),
  CC BY 4.0 (http://creativecommons.org/licenses/by/4.0/). Changed:
  parts joined, turned and scaled.
- Gun models from "Sci-fi - Low Poly - Guns" (CC0 1.0).

The full licences are installed with the app, in its `licenses` folder.
