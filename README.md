# WillieVision 📺

**Every channel. Anywhere. Anytime.**

WillieVision is a TiviMate-style IPTV player for Android TV boxes (NVIDIA Shield, Google TV, Fire TV, and similar). It works with **Xtream Codes** IPTV logins.

> **You need your own IPTV subscription.** WillieVision is only the player. It doesn't come with any channels or content.

---

## 1. Install

**Requirements:** an Android TV / Google TV / Fire TV box running **Android 7 or newer**.

1. Install the free **Downloader** app (by AFTVnews) from your box's app store.
2. Allow Downloader to install apps:
   - **Android TV / Google TV:** Settings → Apps → Security & restrictions → Unknown sources → turn on **Downloader**
   - **Fire TV:** Settings → My Fire TV → Developer options → Install unknown apps → **Downloader**
3. Open Downloader, enter this link and press **Go**:
   **`tinyurl.com/willievision`**
   If the short link ever fails, use the full one: `https://github.com/Willie259x/willievision-updates/raw/main/WillieVision.apk`
4. Choose **Install**, then **Open**.

## 2. Log in

Choose how your provider gave you your service:

**● Xtream login** (best: channels, movies & series, catch-up)
- **Playlist name:** optional, anything you like
- **Server URL:** for example `http://example.com:8080`. Include `http://` and the port.
- **Username** and **Password**

**● M3U link** (live channels)
- Paste the **M3U playlist link** your provider gave you.
- **TV guide link** is optional. Many M3U playlists already include one, and WillieVision uses it automatically.
- If the link is an Xtream-style link (it contains `username=` and `password=`), WillieVision switches to the full Xtream login for you, so you also get movies and series.

Then press **Connect**. The first time, loading the channels and TV guide can take a minute. You can add more playlists, or edit one, any time under **⚙ Settings → Playlists**.

---

## 3. The home screen

The TV guide is the home screen:

- **Top left:** details of the selected show and the clock, with the show's artwork softly in the background (when your guide has pictures)
- **Top right:** a live preview of the channel you last watched, with its quality, for example **1080p · 5.1**
- **Left column:**
  - Quick buttons: 🎬 **Movies**, 📺 **Series**, 🔍 **Search**, ⚙ **Settings**
  - Your **playlist name** button, to switch playlists in one press (only when you have one playlist)
  - Your categories: ★ **Favorites**, 🏆 **My Games**, 🕘 **Recent**, your own 📁 groups, 📂 folders for all playlists, and your provider's groups
  - **More than one playlist?** Under Favorites, My Games, Recent and your 📂 folders, each playlist gets its own section with its name, holding your 📁 groups for that playlist and then its categories. Press **OK** on the name to open or close it (a small dot marks the playlist you're on). **OK** on a category or group of your other playlist takes you straight there. Hold **OK** on a playlist name to open or close them all, or to manage your playlists.
  - **★ Favorites** gathers your favourites from all your playlists in one list; channels from your other playlist play straight from it. A small badge on each logo shows which playlist a channel comes from (the emoji in the playlist's name if it has one, otherwise its first letter). Folders that mix playlists get the badges too.
- **Full-width guide:** once you're in the guide, the left column slides away so the guide fills the screen. Press **◀** at the start of a row (or **Back**) to bring it back.
- **Recent:** hold OK on 🕘 **Recent** → **Clear recent channels** to start fresh.
- **Guide grid:** channel logos and names down the side, shows across. A line with the current time marks *now*, and the guide moves along with the clock so it always opens on what's on now. Live sports and news are tagged **LIVE** (change this in Settings → LIVE badge in the guide).

### Remote in the guide

| Button | What it does |
|---|---|
| ▲ ▼ | Move between channels |
| ◀ ▶ | Move through the shows. ◀ at the start of a row goes to the categories. |
| **OK** | **Show on now:** watch full screen<br>**Earlier show (⟲):** watch it from the start (catch-up)<br>**Later show:** Remind / Record / Record the series / Watch menu |
| ⏪ ⏩ | Jump a whole day back or ahead in the guide |
| **Hold OK** (or Menu) | Channel options (see section 5) |
| **Back** | Jump back to *now* → go to the categories → press twice to exit |
| **Hold Back** | Straight back to the channel you were last watching, full screen |
| **⏯ Play/Pause** | Watch the channel in the preview window full screen |

The channel that's playing has a **▶** on its logo and its name in your accent colour. When you press Back from full screen, it keeps playing in the preview window without reloading.

---

## 4. Watching live TV

| Button | What it does |
|---|---|
| ▲ ▼ / CH+ CH− | Next or previous channel |
| **OK** | Mini guide (see below) |
| **Hold OK** | Options: 🔊 audio track, 💬 subtitles / closed captions, 😴 sleep timer, stream info, record, switch to another copy |
| ◀ ▶ / Info | Now and next info bar |
| **◀ twice** | Flip back to the previous channel — also when you picked the new one in the guide |
| **▶ twice** | Stream info: resolution, frame rate, codec, bitrate, buffer, dropped frames, and **Audio output**: whether Dolby / DTS sound is passed straight to your receiver or decoded by the box |
| ⏺ Record (or red button) | Record this channel now |
| Menu / Guide | Back to the guide. With picture-in-picture on, the channel keeps playing in a corner. |

When you change channel, the last picture stays on screen, gently dimmed, and fades into the new channel instead of cutting to black. A show title too long for the info bar glides slowly across so you can read it whole.

The info bar along the bottom shows the channel, the show, its time and how long is left, plus badges: **LIVE** (or **REWOUND** / **CATCH-UP**), the picture quality (**4K**, **FHD**, **HD**, **SD**), frame rate, sound (**5.1**, **7.1**, **STEREO**), **DOLBY** and **CC** when subtitles are on.

### 📋 Mini guide

Press **OK** while watching and a frosted-glass guide slides in from the left, with the channel you're watching in the middle, softly lit, and the time at the top.

- Each channel shows what's on now with a progress line and how many minutes are left, what's on next, and **LIVE** / **NEW** tags.
- Rest on a channel for a moment and a couple of lines about the show open out underneath it.
- **OK** switches to that channel. **Hold OK** adds it to (or removes it from) ★ Favorites.
- **▶** on a channel shows its next shows. OK on the one on now switches to it; OK on a later one gives **Remind me / Record / Record the series / Watch now**. **◀** goes back to the channel list.
- **◀** or **Back** closes the mini guide.

### ⇄ Backup streams

Providers often list the same channel more than once (for example TSN 1 HD, TSN 1 FHD and TSN 1 4K). If the one you're watching won't play, keeps stalling or its picture freezes, WillieVision switches to another copy by itself (from the same provider first, then from your other playlist if you have one), tells you with a small note, and remembers it, so next time that channel opens straight on the copy that works (after a week it gives the listed one another try). **Hold OK → ⇄ Switch to another copy** lets you pick one yourself, for example a sharper or smoother one, and your pick sticks until you change it.

### ⟲ Start over

Turn it on in **⚙ Settings → Playback → Start over prompt** (3, 5, 10 or 15 seconds; it starts off). Then when you tune in to a show that started a few minutes ago on a catch-up channel (⟲), a small card at the top right offers **OK to watch from the start**, and fades away after the time you picked if you'd rather stay live. Any time, **Hold OK → ⟲ Watch from the beginning** does the same.

### 🏒 Live scores

During NHL, NFL, CFL, MLB, NBA and MLS games, the info bar shows the score and the period or inning, for example **EDM 2 – 3 WPG · 2nd 12:41**, with a soft pulse when the score changes. Games also show their score in the mini guide and in the guide's details. Streams usually run a little behind real time, so the score can be ahead of what you're seeing. Leagues the score service doesn't cover (like the AHL) show no score.

### ❚❚ Paused screen

After a minute paused, the frozen picture gives way to the show's artwork (or the channel's logo), its title and the time, slowly drifting. That's easier on the TV and nicer to look at. Any button brings the paused picture back, and ⏯ carries on playing. This works in movies and episodes too.

### 🎤 Voice & remote control

- Say **"Hey Google, pause"**, **"resume"** or **"rewind"** while you watch live TV, catch-up, movies or episodes.
- The ⏯ and ⏭ ⏮ buttons work on any remote that has them. On live TV, ⏭ ⏮ change channel.
- The TV box's **Now Playing** shows the channel and show.
- Playback pauses for a phone call or when headphones are unplugged (on phones and tablets), and carries on after the call.

### 🔊 Audio, 💬 subtitles & 😴 sleep timer

**Hold OK** while watching anything (live TV, catch-up, movies or episodes; **Menu** also works in movies):

- **Audio:** pick another audio track, like French or English commentary, or 5.1 vs stereo. WillieVision remembers the language for everything you watch next.
- **Subtitles:** turn closed captions or subtitles on or off. Your choice stays on (or off) across channels.
- **Sleep timer:** 15 minutes to 2 hours, or **at the end of this show / movie**. A minute before, a warning pops up with **Keep watching**. Otherwise WillieVision closes so the TV can go to sleep. Recordings keep going.

### ⏸ Pause & rewind live TV

While you watch, WillieVision keeps the last **30 minutes** of the channel. It saves to a USB drive if one is plugged in, otherwise to the box.

- **⏯** pauses and resumes. **OK** also resumes while paused.
- **⏪ / ⏩** jumps back or forward 30 seconds.
- Once you're behind live, **◀ / ▶** jumps 10 seconds and **Back** returns to live.
- A box at the top left shows how far behind live you are.
- On channels with catch-up (⟲), you can rewind further than you've watched: WillieVision switches to the provider's catch-up and goes back to the real start of the show (or earlier). Rewind all the way forward, or press **Back**, to return to live. **Hold OK → ⟲ Watch from the beginning** jumps straight to the start of the show on now.

### ⟲ Catch-up

On channels marked **⟲**, if your provider offers catch-up, choose an earlier show in the guide to watch it from the beginning.

- **◀ ▶** skips 30 seconds.
- **CH+ / CH−** skips 5 minutes.
- **OK** pauses.

---

## 5. Making the channel list your own

**Hold OK on a channel** for:

- **★ Add to / remove from Favorites**
- **↕ Move:** reorder Favorites (across all your playlists). Use ▲▼ to move, then OK to drop.
- **📁 Add to a group:** make your own groups like "Hockey" or "Kids". Hold OK on a group in the left column to rename, move or delete it.
- **📂 Folders for all playlists:** in the same menu, choose **＋ New folder for all playlists**. Add channels to it from any of your playlists; the folder shows on every playlist, and each channel plays from its own playlist without switching. (Reminders and recording work on channels from the playlist you're on.)
- **✎ Rename channel**, with an **Original name** button to undo
- **🖼 Change logo:** use the TV guide's logo, a picture link, no logo, or the original
- **📺 Fix the guide for this channel:** if a channel shows the wrong listings, WillieVision lists the best-matching guide channels with their logo and what's on now — pick one, or search by name
- **Hide channel / hide category**
- **⧉ Multi-view:** choose **2 channels side by side** or **4 channels in a 2×2 grid**. The sound follows the window you're on. With 4, use ◀▶▲▼ to move between windows and OK to pick a channel. Each window uses one connection, so your plan needs to allow 2 or 4.

**Hold OK on a category** in the left column for:

- **↕ Move category** up or down the list
- **✎ Rename category**
- **Hide this category**
- **☑ Choose which categories to show:** a tick list with an **ALL** box at the top, so you can untick everything, then tick just what you want
- **Hide all "US" categories** or **Keep only "US" categories**, for providers with country prefixes

**⚙ Settings → Manage channels** shows every category and channel with tick boxes.

The guide remembers where you were in each category (channel and scroll position), even after the app restarts.

## 6. 🔍 Search

- Find channels by name, and shows by title in the TV guide.
- **Hold OK** on a result to add it to (or remove it from) ★ Favorites.
- **🎤 Voice:** press the Voice button, or **hold OK on 🔍 Search** on the home screen, then say a channel or show.

## 7. 🎬 Movies & 📺 Series

- The top of the screen shows a big picture of the title you're on, with its rating, year, runtime and plot. Rest on a title for a few seconds and its **trailer** plays behind the details, with the sound fading in gently (when your provider includes one). **⚙ Settings → Playback → Trailers in Movies & Series** makes them silent or turns them off.
- Below are rows of posters you scroll sideways: **Continue watching**, **My List**, your Trakt rows, **Recently added**, **Top rated** and one row per category. ▲▼ move between rows, ◀▶ along a row.
- The list on the left jumps straight to any row. **Back** from the posters returns to the list.
- **Clean titles:** provider clutter like "EN | Movie (2023) 4K" is tidied to the real title, with the year and quality shown as tags. Titles without artwork get a designed poster with their name.
- **One poster per title:** when your provider lists a movie or series several times (4K, HD, other languages), it shows once. Movies ask which version when you press Play; series have a **⇄ Version** button on their page.
- Each title has its own page with a big backdrop, the rating ★, age rating, year, runtime, quality and language tags, plot and cast, plus **▶ Play / Resume**, **Play from start**, **🎬 Trailer**, **＋ My List**, and **More like this** for movies.

### 🔍 Search

- **🔍 Search** at the top of the list opens a full search screen. Results appear as you type, movies and series together, and it copes with punctuation and small typos ("spiderman", "batmn").
- Your recent searches are listed, and there's **🎤 voice search**.

### Sort, filter and My List

- **⇅ Sort & filter:** Recently added, Top rated, Newest first or A to Z, plus a genre filter for Series.
- **My List:** press **＋ My List** on a title's page, or hold **OK** on any poster. Movies and Series each have their own, for each playlist.
- **Continue watching** remembers where you stopped. Hold **OK** on a card to remove it or mark it as watched.
- **Series** play the next episode automatically.

### ✔ Trakt.tv

If you use [Trakt](https://trakt.tv), connect it under **⚙ Settings → Trakt.tv**. The TV shows a code: go to **trakt.tv/activate** on your phone or computer and type it in. Each box connects separately.

- **Watched history:** movies and episodes you watch are marked watched on Trakt automatically. Posters show a **✓** for movies you've watched anywhere, and episodes show ✓ too.
- **Resume anywhere:** stop partway and Trakt remembers where. Another box, or any Trakt app, offers **Resume from 52% (Trakt)**.
- **New rows:** Series has **⏭ Up next (Trakt)** and **🔖 Trakt watchlist**. Movies has **⏯ Paused on Trakt** and **🔖 Trakt watchlist**. Only titles your provider actually has are shown.
- **Ratings:** each title's page shows Trakt's rating (♥ %). When a movie or the last episode you're watching ends, you can rate it 1–10. Turn that off in **Settings → Trakt.tv**.

## 8. 🔔 Reminders & 🏆 My Games

- For a later show, choose **🔔 Remind me**. A pop-up with a **Watch** button appears when it starts.
- **🏆 My Games:** open it from the top of the categories, then **✎ Edit teams**. Tick quick picks (Jets, Blue Bombers, Blue Jays, Moose, Oilers, Roughriders) or type any team. WillieVision finds their games in the guide, lists them, and sets a reminder for each new one.

## 9. ⏺ Recording

- **Record now:** press Record while watching, or hold OK in the guide → Record now.
- **Record later:** OK on a later show → **⏺ Record**.
- **Record the series:** OK on a show → **⏺ Record the series (new episodes)**. New episodes are booked automatically as the guide fills in. Repeats and episodes you already have are skipped, when your guide says which episodes are new or which episode it is.
- **Series options:** **⚙ Settings → Recording → Series recordings**. For each show, choose **New episodes only** or every airing, and **Keep the latest** 1, 3, 5 or 10 recordings (older ones are deleted automatically), or stop recording it.
- **Stream limit:** WillieVision knows how many streams your plan allows at once and warns you when a booking would clash. Clashes are marked **⚠ CLASH** in Recordings.
- **Where recordings are saved:** a USB drive if plugged in, otherwise the box. They're **deleted if you uninstall the app**.
- **⚙ Settings → Recordings:** watch or delete recordings. A meter at the top shows how full the drive is, how much your recordings use, and roughly how many more hours fit.
- **⚙ Settings → Recording:** start early or end late by a few minutes (good for sports), and manage series recordings.

---

## 10. ⚙ Settings

Settings opens as a panel on the right, in sections: **Look**, **Channels & guide**, **Playback**, **Recording**, **Account** and **System**. Each row shows a short description and its current setting. **Back** goes up one level (for example Font → Appearance → Settings → guide). Changes to the look apply straight away, and the channel in the preview window keeps playing.

| Setting | What it does |
|---|---|
| Recordings | Your recordings library |
| Appearance | Style, colours, fonts, background and layout (see section 11) |
| Playlists | Add, switch, **edit** (server, username, password) or remove playlists. Shows how many days your subscription has left. |
| Account | Your subscription: when it ends, and how many streams are allowed and in use. You also get a heads-up a week before it ends. |
| Manage channels | Show or hide channels and categories with tick boxes |
| TV guide sources | Use a different guide, or **add extra guides** for channels the main one misses. **Times** moves a guide's shows by 30 minutes to 6 hours, for guides sent in the wrong time zone. |
| Guide days | How many days ahead the guide shows: 1, 2, 3, 5 or 7 |
| LIVE badge in the guide | **Sports & news only** (default): the red LIVE tag only marks games and newscasts that are on now. **Every show on now**, or **Off**. |
| Match TV frame rate | Switches the TV to suit each show or movie for smoother motion. The screen blinks for a second when it switches. |
| Pause & rewind live TV | Turn the 30-minute live buffer on or off |
| Buffer size | Normal, Large or Extra large. Bigger means fewer stalls on a shaky connection, but a slower start. |
| Trailers in Movies & Series | With sound, Silent or Off |
| Backup streams | Switch to another copy of a channel when it won't play or keeps stalling (on unless you turn it off) |
| Start over prompt | Offer the show on now from its start when you tune in late (catch-up channels): Off, or how long the prompt stays up (3, 5, 10 or 15 seconds) |
| Live scores | The score in the info bar during games |
| Paused screen | After 1, 3 or 5 minutes paused, or Off |
| Backup WillieVision | Copy your whole setup to another box on your network, or save/restore a backup file |
| Refresh playlist | Download the channel list, movies and series again from your provider (new channels, new titles). Your favourites, hidden channels and groups are kept. |
| Update TV guide | Download the latest TV guide now |
| Check for updates | Download and install the newest WillieVision. Shows **New: v…** when an update is waiting. |
| Auto start | Open WillieVision automatically when your TV box turns on. Off unless you turn it on. The first time, Android asks you to allow WillieVision to "display over other apps": turn it on and press Back. |
| Start-up screen | Open to the guide, to Favorites, or straight into the last channel full screen |
| Picture-in-picture | Keep the channel playing in a corner while you browse the guide (if your box supports it) |
| Auto-refresh | Refresh channels and guide every night (around 4 AM) or every 12 hours, even when the app is closed |
| Recording options | Start early or end late, and manage series recordings |
| Parental lock | A 4-digit PIN locks chosen categories (they show 🔒). The PIN unlocks them for 2 hours. |
| Trakt.tv | Connect your Trakt account: watched history, watchlist, up next, resume anywhere and ratings |

## 11. Appearance

| Option | Choices |
|---|---|
| Style | Modern Glass, WillieVision Retro, Midnight OLED, Classic TiviMate, Cinema, Black & Gold, Silver & Black, Graphite Titanium, Deep Forest, Arctic Frost, Royal Amethyst, and for the seasons 🎄 Holiday Lights and 🎃 Harvest Night |
| Accent colour | 10 presets, or **🎨 Any colour…** from 48 shades |
| Guide size | Compact, Normal, Large |
| Font | Inter (the WillieVision default), TV standard, Modern, Rounded, Bold Condensed, Retro, Sporty, Futuristic, Elegant, Fun |
| Background picture | None, Northern lights, City at dusk, Prairie night, Waves, City lights blur |
| Home title | Playlist name, a greeting ("Good evening, …"), or your own text |
| Clock | 24-hour, show date, show seconds, big clock |
| Home screen parts | Show or hide the preview window, programme details and quick buttons. When the quick buttons are hidden, Movies, Series, Search and Playlists are in the **☰ Menu** button. |
| Card corners / spacing | Fine-tune the shape of the guide cards and the space between them |

### 💾 Copying your setup to a second box

1. On the box that's already set up: **⚙ Settings → Backup WillieVision → Send my setup to another TV box**. A 4-digit code appears.
2. On the new box: **Backup WillieVision → Receive setup from another TV box**. Pick the first box and type the code.

### Updates

WillieVision looks for a new version when it opens, when you come back to the guide, and every few hours while it's on. When there is one, a card shows the new version number and what's new, with **Update now** or **Later**. Later means it asks again the next day. You can also check any time from **⚙ Settings → Check for updates**. After an update, a **✨ What's new** card lists the new features once.

The first update asks you to allow WillieVision to install apps. Turn on **Allow from this source**, press Back, and choose Update again.

---

## Phones and tablets

WillieVision is made for TV boxes, but also works by touch:
- **Guide:** tap a channel to select it, tap again to watch. Tap the preview window to watch it full screen. Tap **Today** (top-left of the guide) to bring back the categories.
- **Full screen:** tap to show the info bar with **Back**, **Channels**, **Options** and **⏯** buttons. Swipe up or down to change channel, swipe left or right to rewind or jump forward 30 seconds, and hold your finger on the picture for Options.
- **Movies & Series:** tap for the player controls; an **Options** button (audio, subtitles, sleep timer) appears with them.

---

## Troubleshooting

- **Login failed:** check the server address includes `http://` and the port (often `:8080` or `:80`), and that the username and password are exactly as your provider gave them.
- **No TV guide:** wait a minute after first login. If it stays empty, ask your provider for an **XMLTV / EPG link** and add it in **⚙ Settings → TV guide sources**.
- **Wrong listings on a channel:** hold OK on it → **📺 Fix the guide for this channel**.
- **Every show in the guide is an hour (or more) out:** **⚙ Settings → TV guide sources → Times**, and move that guide's times.
- **A channel won't play:** WillieVision tries other copies of it by itself (Backup streams). Otherwise press ▲ then ▼ to retune; some channels are simply down at the provider.
- **Stuttering:** try **⚙ Settings → Buffer size → Large**, and use **▶ twice** to check the stream info.
- **No Dolby / surround on the receiver:** **▶ twice** shows the Audio output. If it says "Decoded", check the Shield's **Settings → Display & Sound → Advanced sound settings → Surround sound** (Auto, or allow your formats manually).
- **Black screen for a second when playback starts:** that's **Match TV frame rate** switching the TV. Turn it off in Settings if you prefer.
- **Multi-view or recording stops the other stream:** your plan probably allows only 1 connection at a time. **⚙ Settings → Account** shows how many your plan allows.
- **Forgot the parental PIN:** clear WillieVision's data in the box's app settings. This also clears your logins and settings, so make a backup first.
