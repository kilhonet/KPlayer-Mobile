# KPlayer

**A free video player app for iPhone and Android that plays MKV and AVI videos with SMI and SRT subtitles, no converting needed. It also streams videos straight from your NAS or PC.**

<!-- languages -->
<p>
<picture><img src="assets/languages/en-active.svg" width="66" height="20" alt="English"></picture>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<a href="README.fr.md"><img src="assets/languages/fr.svg" width="66" height="20" alt="Français"></a>
<a href="README.es.md"><img src="assets/languages/es.svg" width="66" height="20" alt="Español"></a>
<a href="README.pt-BR.md"><img src="assets/languages/pt-BR.svg" width="66" height="20" alt="Português (Brasil)"></a>
<a href="README.it.md"><img src="assets/languages/it.svg" width="66" height="20" alt="Italiano"></a>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B%20%C2%B7%20iOS%2016.4%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=app.kilho.kplayer)
[![App Store](https://img.shields.io/badge/App%20Store-download-0D96F6)](https://apps.apple.com/app/id6839947869)

> This document is a translation. If anything differs, the [Korean version](README.ko.md) is authoritative.

![KPlayer playlist with thumbnails, the player with its buttons and progress bar, and a video with subtitles](images/kplayer-en.webp)

## Overview

A movie that plays fine on your PC sometimes won't open on your phone, or it has a picture but no sound, or the subtitles come out in an alien language. KPlayer is a video player that opens those files **as they are, without converting**. It reads MKV, AVI, WMV and TS videos, AC3 and DTS sound, and SMI, SRT and ASS subtitles directly.

There is no need to copy videos to your phone, either. Connect to a **NAS such as Synology, or a Windows shared folder**, browse the folders and tap a video to play it. The subtitles beside it come along.

Set the brightness and volume with one hand, keep the video in a small picture-in-picture (PiP) window while you use other apps, or just listen with the screen off. A video you left halfway picks up where you stopped.

## Features

- **23 video formats** — from MP4, MKV, AVI, MOV, WMV, WebM and FLV to TS, M2TS, VOB and RMVB. No codecs to install.
- **AC3 and DTS sound** — the audio found in many movie files plays as it is.
- **Subtitles found for you** — SMI, SRT, ASS and VTT files with the same name as the video load along with it. Older Korean subtitle files come out readable, too.
- **Play straight from a NAS or PC** — connect over SMB (Windows share, NAS) or WebDAV. Nothing to download.
- **Playlist** — add whole folders, drag to reorder, repeat all, repeat one or shuffle. The list is still there after you close the app.
- **Resume** — remembers your position in each video.
- **Gestures** — double-tap to skip 10 seconds, swipe sideways to move through the video, swipe up or down for brightness and volume, pinch to zoom. You can change what each gesture does, or turn it off.
- **Picture-in-picture (PiP)** — keep watching while you use other apps. (Android 8.0 or later, iPhone)
- **Background play** — the sound continues with the screen off, and you can pause or go to the next video from the lock screen.
- **Screen rotation** — automatic, portrait lock or landscape lock. Your choice stays for the next video.
- **Open from your file manager** — tap a video there, choose KPlayer, and it plays.
- **Dark screens and 22 languages**

## Download / Installation

- **Android** — [Get it on Google Play](https://play.google.com/store/apps/details?id=app.kilho.kplayer)
- **iPhone** — [Download on the App Store](https://apps.apple.com/app/id6839947869)

On a computer, use [KPlayer for Windows and macOS](https://github.com/kilhonet/KPlayer). Its page is <https://kilho.net/kplayer>.

## Usage

### Getting started

![1 tap the play button on the first screen, 2 tap Add, 3 open the folder with your videos and 4 tap a video name](images/start-en.webp)

1. Open KPlayer and tap the **play button** in the middle (1 in the picture).
2. When the empty playlist appears, tap **Add** (2).
3. Open the folder with your videos (3).
4. **Tap a video's name** and it is added to the playlist and starts playing (4).

**Android** — the first time you open the folder screen, it asks for access to your videos. Allow it, and only the folders that contain videos are shown.

**iPhone** — the folder screen has **KPlayer** (KPlayer's own folder), **Photos** and **Add another folder**. Photos asks for access the first time you tap it. For videos in the Files app, choose their folder once with **Add another folder**, and it opens straight away from then on.

Next time the playlist is still there, so all you do is tap a video.

### The player

![The player with numbers: 1 folder and file name 2 settings 3 play and pause 4 progress bar 5 previous, pause, next 6 time 7 subtitles 8 rotate screen 9 playlist](images/player-en.webp)

Tap the screen once to show the buttons. They disappear by themselves after 2 seconds.

| No. | Item | Description |
|---|---|---|
| 1 | Title | `Folder > File [number/total]` |
| 2 | Settings | Opens the settings while you watch |
| 3 | Play / Pause | Switches each time you tap it |
| 4 | Progress bar | Tap or drag to move. The time appears above it as you drag |
| 5 | Previous · Pause · Next | Goes to the previous or next video in the playlist |
| 6 | Time | Current position / total length. In portrait it is above the progress bar |
| 7 | Subtitle | Turns subtitles on and off. Gray means off |
| 8 | Rotate screen | Switches in this order: **Auto-rotate** → **Portrait lock** → **Landscape lock** |
| 9 | Playlist | Opens the playlist while the video keeps playing |

### Gestures

![Double-tap the right side to go 10 seconds forward, swipe sideways to move, swipe up on the left for brightness and on the right for volume](images/gestures-en.webp)

| Gesture | Result |
|---|---|
| Tap once | Shows or hides the buttons |
| Double-tap the left or right | 10 seconds back or forward |
| Double-tap the middle | Pauses or plays again |
| Swipe sideways | Moves back or forward. From one edge of the screen to the other is 2 minutes |
| Swipe up or down on the left | Brightness. It changes in this app only and returns to normal when you leave |
| Swipe up or down on the right | Volume |
| Spread or pinch two fingers | Makes the picture larger or smaller |

Change what each gesture does in **Settings → Touch controls**.

### Choosing videos in folders

![The folder screen with numbers: 1 folders with videos 2 servers 3 Add server 4 current location 5 video name 6 check box 7 Select all 8 Deselect all](images/folders-en.webp)

Tap **＋** at the bottom of the playlist to open it. The picture shows the Android screen.

| No. | Item | Description |
|---|---|---|
| 1 | This device | Folders with videos. On iPhone you see KPlayer, Photos and the folders you added |
| 2 | Servers | The NAS and PCs you connected. **Long-press** one to edit or remove it |
| 3 | Add server | Connects a new NAS or PC |
| 4 | Current location | Tap an earlier name to go up to that folder |
| 5 | Video name | Tap to add it to the playlist and play it right away |
| 6 | Check box | Adds the video to the playlist or takes it out, without playing. A checked video is in the playlist |
| 7 | Select all | Adds every video in this folder and its subfolders |
| 8 | Deselect all | Takes the same videos out of the playlist. The files stay where they are |

Files are sorted by number, so `Episode 2` comes before `Episode 10`.

### Watching with subtitles

![With Spring 01.smi beside Spring 01.mkv and Spring 02.ko.srt beside Spring 02.mkv, the subtitles appear with the video](images/subtitles-en.webp)

1. Put the subtitle file in the **same folder** as the video.
2. Give it the same name as the video. For `Movie.mkv`, any of `Movie.smi`, `Movie.srt` and `Movie.en.srt` works.
3. Add the video to the playlist and play it. The subtitles appear by themselves, and the playlist shows a **Subtitle** mark.

Tap the subtitle button to turn them off for a while. Videos on a NAS get their subtitles in the same way. If you put a new subtitle file next to a video that is already in the playlist, remove the video from the list and add it again.

### Playlist

![The playlist with numbers: 1 video and details 2 video now playing 3 position 4 repeat 5 shuffle 6 add 7 remove 8 swipe left to remove 9 hold and drag to move](images/playlist-en.webp)

| No. | Item | Description |
|---|---|---|
| 1 | Video | Tap to play. Videos on your phone show a scene, their length, resolution and size |
| 2 | Yellow name | The video playing now, or the last one you watched |
| 3 | Time | Where you stopped. Tap the video to go on from there |
| 4 | Repeat | **No repeat** → **Repeat all** → **Repeat one** |
| 5 | Shuffle | Plays in random order |
| 6 | ＋ | Adds more videos from folders and servers |
| 7 | − | **Remove the one playing** or **Remove all** |
| 8 | Swipe left | Removes that video from the list |
| 9 | Hold and drag | Changes the order |

Removing only takes videos out of the playlist. The files stay where they are.

### Watching videos on your NAS or PC

![1 enter the address and login in Add server, 2 pick the server in the folder screen, and the video plays without downloading](images/nas-en.webp)

1. In the folder screen, tap **Add server**.
2. Fill in **Address**, **User** and **Password** (1 in the picture). **Name** can be left blank.
3. Tap **Check and save**. Once connected, it appears under **Servers** in the folder screen.
4. Tap the server (2), browse the folders and tap a video's name to play it right away.

| Connect to | Example address |
|---|---|
| Windows shared folder | `smb://192.168.0.20/video` or `\\192.168.0.20\video` |
| NAS shared folder (Synology and others) | `smb://192.168.0.10/video` |
| When you don't know the share name | `smb://192.168.0.10` — lists the shares |
| WebDAV | `http://192.168.0.10:5005/video` (5006 for https) |

The user and password are the ones you use to sign in to the NAS or PC. The password is kept in your phone's secure storage. If your iPhone asks for access to the local network, allow it.

### Opening from your file manager

![1 tap a video in the file manager, 2 choose KPlayer, and it plays right away](images/openwith-en.webp)

You don't have to open KPlayer first. The video you play is added to the end of the playlist.

- **Android** — tap a video in your file manager and choose **KPlayer**. You can also choose it from **Share**. To open videos with KPlayer every time, tap "Always". Going back returns you to the file manager you came from.
- **iPhone** — tap a video in the **Files** app and choose **KPlayer**.

### Watching and listening while you use other apps

![Choose what happens when you leave the app: keep watching in a small window, or listen with the screen off](images/leave-en.webp)

Choose in **Settings → When leaving the app**.

| Value | Result |
|---|---|
| Keep playing in PiP | Go to the Home screen while a video plays and it continues in a small window (default) |
| Keep playing the sound | The sound continues on the Home screen or with the screen off |
| Pause | Pauses when you leave |

In the notification and on the lock screen you can play, pause, go to the previous or next video and change the position. Playback pauses by itself when you unplug your earphones or get a call.

### When you want to…

**Play an MKV file on your iPhone**
Don't convert it to MP4. Tap the video in the Files app and choose KPlayer, or open the folder with your videos using **Add another folder**.

**Fix a video with no sound on Android**
The file often has AC3 or DTS sound. Open it with KPlayer and you hear it, with no codec to look for and install.

**Read SMI subtitles that come out garbled**
Leave the subtitle file as it is. KPlayer works out the text encoding by itself, so even ten-year-old Korean subtitles are readable.

**Watch AVI and WMV videos you saved long ago**
Add the treasures you dug up from an old hard drive just as they are. Only the picture quality is nostalgic.

**Check MTS or TS videos from a camcorder**
Open them on your phone right away instead of waiting for a conversion.

**Watch a series from episode 1**
Open the folder of the series, tap **Select all**, then tap episode 1 in the playlist. When one ends, the next begins. The promise to watch just one before bed can start next week.

**Add a series with a folder for each season**
Tap **Select all** in the top folder. The videos in the subfolders are added too, in folder order.

**Continue a movie you left halfway**
Tap it again in the playlist and it starts where you stopped. The time beside the name tells you how far you got.

**Watch movies from your NAS in bed**
Add the server once and pick videos straight from the folder screen. No waiting while several gigabytes are copied to your phone.

**Watch videos from your PC on your phone**
Share a folder in Windows and connect to `smb://PC-address/share-name`. No cable, no copying.

**Watch videos on a hard drive plugged into your router**
Connect to `smb://192.168.0.1/share-name` and enter the account you set in the router.

**Listen to a lecture while you do the dishes**
Set **When leaving the app** to **Keep playing the sound** and turn the screen off. Pause and skip from the lock screen.

**Listen to concert videos like music**
Use **Keep playing the sound** together with **Repeat all** and **Shuffle**. Your folder becomes a concert hall.

**Reply to messages while you watch**
Go to the Home screen and the video continues in a small window, where you can pause and skip. If your reply is a little late, blame the video.

**Keep a video from playing on in a meeting**
Set **When leaving the app** to **Pause**, and it goes quiet the moment you go to the Home screen.

**Stop the sound when your earphones come out on the train**
Playback pauses at once. The person next to you never learns what you like to watch.

**Watch with one hand on your commute**
Double-tap with your thumb to skip, and swipe up or down for brightness and volume.

**Have the volume on the left because you are left-handed**
In **Touch controls**, set **Drag up/down on the left** to **Volume** and the right side to **Brightness**.

**Keep the brightness and volume steady when you doze off**
In **Touch controls**, set that gesture to **Off**. Change the volume with your phone's volume buttons.

**Watch with the lights off**
Swipe down on the left of the screen to make it darker. When you leave the app, your phone's brightness returns to normal.

**Find a scene near the end of a two-hour movie**
Drag the progress bar to get there in one go. For longer jumps by swiping, set **Drag sideways** to **Seek 5 min**.

**Go over an exercise or a guitar fingering again**
Set **Double tap** to **Skip 5 s** and double-tap the left of the screen. It is just right for short steps back.

**Read small text in a video**
Spread two fingers to enlarge the picture. It is handy for blackboards and slides in lectures.

**Get rid of the black bars above and below a movie**
Spread two fingers a little and the video fills the screen.

**Keep the screen from rotating when you lie down**
Tap the rotate button and choose **Landscape lock**. It stays that way for the next video.

**Watch videos filmed in portrait**
With **Auto-rotate**, portrait videos start in portrait and wide videos in landscape.

**Play the same cartoon again and again for a child**
Turn on **Repeat one**. In a few days the parents will know every line by heart, too.

**Prepare videos for a flight**
Videos stored on your phone play without the internet. Put them in the playlist in order before you leave.

**Turn subtitles on and off to learn a language**
Listen first with the subtitles off, then turn them on and **double-tap** to go back 10 seconds and check.

**Watch a video you received in a messenger (Android)**
Choose KPlayer from the video's **Share** menu.

**Copy videos from a computer to your iPhone**
Connect by USB and put the videos and subtitles in KPlayer's file sharing folder. They appear under **KPlayer** in the folder screen.

### Frequently asked questions

#### How do I play MKV files on an iPhone?

Get KPlayer from the App Store, tap the MKV video in the Files app and choose KPlayer. There is no need to convert it to MP4.

#### How do I add subtitles to a video on Android?

Put the subtitle file in the same folder as the video and give it the same name. Open the video in KPlayer and the subtitles appear by themselves.

#### How do I fix garbled SMI subtitles?

Leave the subtitle file as it is and open the video with KPlayer. It also reads Korean subtitles saved in the older encoding.

#### How do I play a video in the background on an iPhone?

Choose **Keep playing the sound** in **Settings → When leaving the app**, play the video and turn the screen off. Control it from the Control Center and the lock screen.

#### How do I play videos from a Synology NAS on my phone?

In **Folders → Add server**, enter `smb://NAS-address/shared-folder` and your NAS account, and save. Tap a video under **Servers** in the folder screen and it plays without downloading.

#### How do I skip 10 seconds in a video?

Double-tap the right side of the screen to go 10 seconds forward, or the left side to go 10 seconds back. Change it to 5, 15 or 30 seconds in **Settings → Touch controls → Double tap**.

#### If I remove a video from the playlist, is the file deleted?

No. It only leaves the playlist, and the file stays where it is.

#### Is KPlayer free?

Yes. You can get it for free on Google Play and the App Store.

## Settings

![The settings and touch controls screens with numbers](images/settings-en.webp)

Open them with the button at the top right of the first screen or the player.

| No. | Item | Values | Default |
|---|---|---|---|
| 1 | Language | System, 22 languages | System |
| 2 | Touch controls | 6 to 10 below | — |
| 3 | When leaving the app | Keep playing in PiP, Keep playing the sound, Pause | Keep playing in PiP |
| 4 | Contact Us | Send a question or a wish and get an answer | — |
| 5 | Licenses | Open-source software used in the app | — |
| 6 | Drag sideways | Seek 1, 2 or 5 min, Off | 2 min |
| 7 | Drag up/down on the left | Brightness, Volume, Off | Brightness |
| 8 | Drag up/down on the right | Brightness, Volume, Off | Volume |
| 9 | Double tap | Skip 5, 10, 15 or 30 s, Off | 10 s |
| 10 | Pinch | Zoom, Off | Zoom |

## Requirements

- Android 7.0 or later (Android 8.0 or later for the small window)
- iPhone: iOS 16.4 or later
- For videos on a NAS or PC, a network connected to that device

## Updates

New versions come through Google Play and the App Store. With automatic updates turned on in the store, you always have the latest version.

## License

KPlayer is **freeware**. You can download and use it for free.

The video shown in the pictures is [Spring](https://studio.blender.org/films/spring/) © Blender Foundation, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Links

- Google Play: <https://play.google.com/store/apps/details?id=app.kilho.kplayer>
- App Store: <https://apps.apple.com/app/id6839947869>
- KPlayer for PC (Windows · macOS): <https://github.com/kilhonet/KPlayer> · <https://kilho.net/kplayer>
- Website: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
