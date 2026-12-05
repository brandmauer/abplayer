<div align="center">

<img src="screenshots/logo.png" alt="ABPlayer">

**An audiobook and radio player for Android that remembers your place, falls asleep with you and replays any passage in one tap.**

[English](README.md) | [Русский](README.ru.md)

<table>
<tr><td align="center" valign="top"><img src="screenshots/sc.main.jpg" width="230"><br><sub>Player</sub></td><td align="center" valign="top"><img src="screenshots/sc.sleep.jpg" width="230"><br><sub>Sleep timer</sub></td><td align="center" valign="top"><img src="screenshots/sc.time.jpg" width="230"><br><sub>A–B repeat</sub></td></tr>
<tr><td align="center" valign="top"><img src="screenshots/sc.sound.jpg" width="230"><br><sub>Equalizer</sub></td><td align="center" valign="top"><img src="screenshots/sc.power.jpg" width="230"><br><sub>Power saving</sub></td><td align="center" valign="top"><img src="screenshots/sc.radio.jpg" width="230"><br><sub>Radio</sub></td></tr>
</table>

</div>

ABPlayer is built for long listening. The main screen holds everything an audiobook needs: position, sleep timer, A–B repeat, bookmarks and sound. Settings stay one swipe away. Radio, playlists and favorites live in the same quiet interface.

## Why ABPlayer

- **Simple:** a swipe between settings, the player and the playlist; the rest is one tap away.
- **Clean:** dark, light or system theme, any accent color, large readable controls.
- **Made for books:** hundreds of hours, and you never lose your place.
- **Convenient:** the sleep timer and A–B repeat sit on the main screen, not deep in menus.

## What you get

**Listening**
- Position is remembered **for every track**; a bookmark is one tap, and a second tap jumps back to it.
- **Smart rewind:** after a pause of a minute playback resumes 5 s earlier, after an hour 20 s, after a day 60 s.
- **Chapters** read from the files (m4b, m4a, mp4 and mp3 CHAP frames), or a folder of files played as one book.
- **Continue listening**, favorites and **My audio biography**: an archive of finished books.
- Seek buttons with a step up to 300 s; long-press on track buttons rewinds by minutes.

**Sleep timer**
- On the main screen: one tap starts it, the next adds time without resetting.
- Until the end of the track or the playlist (stops at the chapter boundary even with repeat on), 15, 30, 60 minutes or any time up to 1440.
- The volume fades out over the last minute; **knock twice** on the phone to extend the timer.
- The player pauses and saves the position: in the morning you continue from the same word.

**A–B repeat**
- Mark the start and end of a passage right on the main screen. For long tracks, point A is set where you pressed Play.
- **Zoom A ↔ B** stretches the slider over the fragment for precise seeking; **loop** returns to A with about 60 ms accuracy.

**Sound**
- **10-band equalizer** (31 Hz – 16 kHz) with presets Flat, Bass, Rock and your own.
- Speed in semitones from −12 to +12 and separate pitch; preamp, balance and fine volume in 1% steps (can be bound to the volume buttons).
- Hardware decoding (offload) on Android 10 and newer for a longer battery life.

**Radio and streams**
- Stream links, **m3u, m3u8 and HLS**; the song title from the broadcast runs under the station name.
- Station groups, editing of name, address and cover; if a station stops responding, the player switches to the next one.

**Library**
- Import folders with subfolders, covers from tags, grouping by folder, sorting, search, playlists and favorites.
- **Open with…** and **Share** from any file manager send a file to the Default playlist; control from the notification and the lock screen.
- Folder access management: the app reads only the folders you choose.

**Power saving**
- Five profiles, from maximum saving to quality, plus manual mode.
- Switches automatically by battery level or together with the Android battery saver.

**Statistics and data**
- Listening time and goals, share and export of the statistics.
- **Export everything** into one archive (settings, playlists, bookmarks, positions, statistics, finished books); a new phone sounds like the old one.
- Settings export, playlists export and import.

**Android TV and automation**
- TV mode: remote control, large scale; after the TV wakes up, playback resumes with the volume rising from zero.
- Control from **Tasker** and other apps with broadcast commands.
- Interactive tour and built-in help.

## Supported files

| Type | Extensions |
|---|---|
| **Audio** | .mp3, .m4a, .m4b, .aac, .wav, .ogg, .oga, .opus, .flac, .wma, .amr, .mka |
| **Station lists and streams** | .m3u, .m3u8, HLS, direct stream links |

## What makes it unique

Many players play audiobooks. ABPlayer is unique as a **combination** of things a listener of long books needs, each placed where the hand expects it.

- The sleep timer, A–B repeat, bookmarks and equalizer are not hidden in settings: they are on the player screen.
- Smart rewind, per-track positions, chapters and the archive of finished books keep your place and your history.
- A ten-band equalizer, pitch in semitones and 1% volume steps make speech clear on the subway and soft at night.
- Radio, a power-saving profile and a TV mode live in the same app and the same style.
- Everything moves with you: one archive restores the whole library and the settings.

## No ads, no tracking

- **No ads, analytics or third-party trackers.**
- **No accounts:** the developer does not create accounts and does not collect, sell or share personal data.
- **Works offline:** the internet is needed only for online radio.
- **Minimum permissions:** no microphone, camera, contacts or location; no unrestricted access to storage, only the folders and files you pick.
- **Your data stays with you:** playlists, positions, bookmarks and settings are stored on the device.

## Quick start

1. Download the APK from **Releases** and install it (Android 7.1 or newer).
2. Tap **+** and add files, a folder or a radio stream.
3. Press Play. Set the sleep timer or A–B points right on the main screen.

## Screenshots

<table>
<tr><td align="center" valign="top"><img src="screenshots/sc.play.jpg" width="230"><br><sub>Library</sub></td><td align="center" valign="top"><img src="screenshots/sc.fav.jpg" width="230"><br><sub>Favorites</sub></td><td align="center" valign="top"><img src="screenshots/sc.settings.jpg" width="230"><br><sub>Playlists and settings</sub></td></tr>
<tr><td align="center" valign="top"><img src="screenshots/sc.theme.jpg" width="230"><br><sub>Accent color</sub></td><td align="center" valign="top"><img src="screenshots/sc.help.jpg" width="230"><br><sub>Built-in help</sub></td><td align="center" valign="top"><img src="screenshots/sc.about.jpg" width="230"><br><sub>About</sub></td></tr>
</table>

*Screenshots are taken in the Russian interface; the app also has an English one.*

## Permissions

Internet, network and Wi-Fi state (radio only), notifications (control from the lock screen), foreground service and wake lock (playback with the screen off), vibration.

## Acknowledgements

Playback is built on [AndroidX Media3](https://developer.android.com/media/media3); speed and pitch change uses Sonic, part of Media3.
