# jinsb source — VideoWallpaper

A source for [jinsb](https://github.com/34306/jinsb). Add this address in the app's **Sources** tab:

    https://raw.githubusercontent.com/amania-Jailbreak/jinsb-source/main/repo.json

Then install **VideoWallpaper** from the source and switch it on in the Tweaks tab.

## What the script does

Plays a looping video behind the lock screen and the home screen (an `AVPlayerLayer` in SpringBoard's wallpaper
window, above the poster). It pauses while an app is in front, in the always-on display and when the screen is off.

Settings (Tweaks tab → VideoWallpaper):

| setting | what it does |
|---|---|
| Show the video wallpaper | the master switch |
| Lock screen | show the video on the lock screen |
| Home screen | show the video on the home screen |
| Muted | play without sound |
| Pause while an app is open | stop the video while an app is in front |
| Video address | the web address of the video (mp4 / mov); the default is the bundled loop in this repository's host repo |

A script tweak cannot pass blocks to SpringBoard, so this version has no catalog browser or file picker; the video is
played from its address. The full version (catalog, download progress, library, pick from Photos / Files) is the
compiled tweak in the jinsb app.

## Build

    tools/make_source.py vw_source -o vw_public   # (in the jinsb checkout) then copy vw_public here

Licence: GPL-3.0 (it runs inside jinsb).
