<p align="center">
  <img src="screenshots/icon.png" width="96" alt="YT Shield icon">
</p>

<h1 align="center">YT Shield</h1>
<p align="center"><b>Ad-free YouTube and Spotify on the laptop and the phone, with your own accounts.</b></p>

> **Showcase repository.** This page describes the project and shows it working. The source
> code is kept private and is not published here.

| Part | Runs on | What it is | Version |
|---|---|---|---|
| **YT Shield extension** | Opera GX, Chrome, Edge, Brave | Removes ads from youtube.com and Spotify's web player | 1.3.0 |
| **Shield Tube** | Android 8 and newer | Native YouTube app | 0.1.0, in active development |
| **Shield Sound** | Android 8 and newer | Native Spotify app | 0.1.1, in active development |
| **Userscripts** | Firefox on Android, Safari on iPhone, iPad and Mac | The extension's engines for browsers without Chrome extensions | 1.3.0 |
| **YT Shield app** | Android 8 and newer | The first app: both websites in one shell. Replaced by the two native apps | 1.3.2 |

## The problem

Most ad blockers, including the one built into Opera GX, **block requests to ad servers**.
YouTube's player expects those requests to succeed. When they fail, it knows a blocker is running
and shows the *"Ad blockers are not allowed on YouTube"* warning.

## The approach

YT Shield doesn't block a single request. In the browser it runs before the site's own code and
**removes the ad instructions from the data the site receives**, so the player never learns that
an ad was planned. On the phone, the native apps go further: they have their own screens and their
own player, which fetches only the video or the song.

---

## Shield Tube

A YouTube app written from scratch in Kotlin and Jetpack Compose. Each video card takes its
colours from the video's own picture.

<p>
  <img src="screenshots/tube-home.png" width="200" alt="Shield Tube home with coloured video cards">
  <img src="screenshots/tube-watch.png" width="200" alt="Shield Tube watch page with chapters">
  <img src="screenshots/tube-channel.png" width="200" alt="Shield Tube channel page">
  <img src="screenshots/tube-settings.png" width="200" alt="Shield Tube settings with SponsorBlock categories">
</p>

- **Your account:** home, subscriptions, history, playlists, Watch later and Liked videos. Videos
  continue where you stopped.
- **Player:** seek previews, chapters, the most-replayed graph, double-tap and swipe to seek,
  2× while held, screen lock, 0.25× to 4× speed, quality, audio tracks and captions.
- **Sound:** Stable volume evens out loud and quiet parts; Voice boost lifts speech.
- **Around the video:** comments you can write, reply to and like, plus description, transcript and
  queue, under the video or beside it in full screen.
- **Shorts, channels, search:** with YouTube's filters and voice search.
- **Downloads:** single videos or whole playlists, on Wi-Fi only if you want. Without a connection
  the app opens on them.
- **On the phone:** picture-in-picture, media notification, new-upload notifications, widget and
  shortcuts. Leaving the app pauses the video; closing it stops the video.

## Shield Sound

A Spotify app, also written from scratch, set in tall condensed type.

<p>
  <img src="screenshots/sound-home.png" width="200" alt="Shield Sound home">
  <img src="screenshots/sound-playlist.png" width="200" alt="Shield Sound playlist">
  <img src="screenshots/sound-now-playing.png" width="200" alt="Shield Sound now playing with lyrics">
  <img src="screenshots/sound-library.png" width="200" alt="Shield Sound library">
</p>

- **Your account:** playlists, albums, artists, podcasts, likes and search, on a free account.
- **Playlists:** create, rename and delete them, add and remove songs, or save someone else's.
- **Full songs, no ads:** even volume, crossfade, equaliser, sleep timer and downloads.
- **Now Playing:** time-synced lyrics where Spotify has them, and the queue. Music goes on with the
  screen off.
- **Quick skips:** the next songs are looked up while the current one plays.
- **Profiles:** other listeners' public playlists, followers and following.
- **On the phone:** like, shuffle and repeat in the media notification, a widget, Android Auto and
  the Assistant.

### How the two apps play

```mermaid
flowchart LR
    UI["Native screens"] --> Data["Your YouTube or Spotify data"]
    UI --> Queue["Queue"]
    Queue --> Player["One shared player<br/>(Media3)"]
    Player --> YT["YouTube / YouTube Music"]
    Queue -.->|"only what our player cannot play"| Page["The official web player,<br/>hidden (GeckoView)"]
```

Shield Sound takes your music from Spotify and plays each song from YouTube Music. A song must
match by title, artist, length and version, so covers, live and slowed recordings are refused.
When nothing matches, Spotify's own web player plays it. If a match is still wrong, **Wrong song?**
offers others and remembers your choice.

---

## Browser extension

<img src="screenshots/popup.png" width="300" align="right" alt="YT Shield popup with switches and counters for YouTube and Spotify">

**YouTube**

- Ads before and during videos, and ads in the feed, search and Shorts, are taken out of the data.
- **No place left for an ad.** Since 1.3.0 the last part of the ad data goes too. Before that, an ad
  could get through now and then.
- **Safety net:** an ad that still starts is covered, muted and skipped. If it won't end within
  5 seconds, the video is loaded again where it was.
- Sponsor segments read out by creators are skipped with the community
  [SponsorBlock](https://sponsor.ajay.app) list. Only four characters of a hash of the video's ID
  are sent.
- If the ad-blocker warning appears, it is removed and the video goes on.
- The extension checks every 5 minutes that it is running in your tabs, and repairs itself.

**Spotify web player**

- Requests for ads get a proper but empty answer: "no ad available".
- An audio ad that still starts is muted and fast-forwarded.
- Banners, takeovers and Premium prompts are hidden.

<br clear="right">

**Desktop: the video, not an ad** · **Mobile site**

<p>
  <img src="screenshots/desktop-watch.png" width="560" alt="YouTube watch page with no ad">
  <img src="screenshots/mobile-watch.png" width="200" alt="Mobile YouTube with no ad">
</p>

**Search results without promoted listings**

<img src="screenshots/desktop-search.png" width="560" alt="YouTube search with no promoted results">

## The first Android app

Before the native apps there was one app that showed both websites with the extension built in, with
a mini player, gestures and background play. It still works, and Shield Tube and Shield Sound
replace it.

<p>
  <img src="screenshots/app-mini-player.png" width="180" alt="First app: mini player over YouTube">
  <img src="screenshots/app-shield.png" width="180" alt="First app: shield panel with counters">
</p>

---

## Test results

| What | Result |
|---|---|
| Extension unit tests | 53 of 53 pass |
| Ads in Chrome on live YouTube | None in about 45 page loads with 1.3.0. Before, about 1 in 6 loads with a planned ad showed it |
| Android unit tests | All pass, for both apps and their shared parts, along with lint and the release builds |
| Fast scrolling on Home | 45 fast flings in each app without a crash (emulator) |
| Video start in Shield Tube | 1.6 to 4 s; 9.7 s once, right after installing (emulator) |
| Storage Shield Sound builds up | From about 420 MB down to 110 MB on the test device |

Every pull request is checked by unit tests, lint and builds of both apps.

## Known limits

- In the browser, a video that had an ad planned starts after about 6 seconds, because YouTube holds
  it back. Other videos start normally.
- On YouTube's mobile website, an ad may start before it is skipped.
- Each Android app is about 187 MB. Nearly all of it is the browser engine used for signing in,
  for Spotify's data and for the backup player.
- Songs that Shield Sound plays from YouTube Music don't count in Spotify's history or
  recommendations.
- YouTube and Spotify change often, and a change can break something until it is fixed.
- The Safari scripts have not been tested on a real Mac.

## Privacy

No analytics, no tracking and no accounts of its own. Sign-ins stay in the browser or in each app's
private storage on the phone.

## Built with

Kotlin · Jetpack Compose · Media3 · GeckoView · NewPipe Extractor · Room · JavaScript ·
Chrome Extensions Manifest V3 · Userscripts · Robolectric · Roborazzi · Playwright · GitHub Actions

## About the pictures

The Shield Tube and Shield Sound pictures come from the apps' own screenshot tests. The names, songs
and videos in them are invented, and the artwork was drawn in afterwards. The numbers in the
extension's popup are examples too.

A personal project, not affiliated with Google, YouTube or Spotify. Removing ads and using
unofficial apps is against the terms of both services.

---

<p align="center">Built by <a href="https://github.com/Jinadev15">Jinadev15</a>. Source available privately.</p>
