# Garland Music — Music Player Starter, Better Than Spotify for Real People

**Price: US$49 one-off**

A simple, single-file music player template. No account, no subscription, no
streaming catalogue — the buyer owns the file and runs it in their own browser.

## The look — Spotify-style, Aussie theme

- Dark theme like Spotify (dark background `#121212`, light text, rounded
  player cards and pill buttons), but with Aussie colours instead of
  Spotify's green: Aussie green `#00843D` and gold `#FFCD00`.
- Header: "Garland Music — Aussie Made", with an AUSSIE tag and a
  green-and-gold "GREEN & GOLD • SOUTHERN CROSS • MADE IN AUSTRALIA" strip.
- Gold progress bar, gold active playlist tab, gold liked hearts, and a
  green border on the recommendations box. No Spotify logos, names or
  trademarks are used in the player itself.
- Still a single file, works offline, no external requests.

## What it does

- Plays demo tones using the Web Audio API — no audio files needed to try it
- 10 demo playlists, 50 made-up tracks in total (5 per playlist)
- Play / pause / next / previous
- Shuffle (random order within the current playlist) and Repeat
  (off → all → one)
- Recommendations: "Because you liked X, try Y" — a simple demo match
  on the genre of tracks you like, up to 3 suggestions
- Volume control
- Search across all 50 tracks (title, artist and playlist)
- Like button (♥) per track, and a Like button for the track now playing
- Progress bar and elapsed / total time
- Playlist tabs to switch between playlists
- Works offline in a browser — open `player.html` and it works

## What it does NOT do

- It is **not Spotify**, and it is **not a copy of Spotify**.
- It does **not** include any Spotify music, any copyrighted music, or any
  audio files at all. Every track name is made up, and the sound is a
  generated tone (one frequency per track).
- It does **not** have Spotify's catalogue, streaming, or artist pages.
  It has a simple demo recommendations box (genre match on the 50 demo
  tracks), not a streaming recommendation engine. It is a player
  *template*, not a streaming service.
- It does **not** stream from the internet, need an account, or need a key.

## Setup — 5 steps

1. Unzip the pack.
2. Open `player.html` in any modern browser (Chrome, Edge, Firefox, Safari).
3. Click a track to play it. The tone plays; the progress bar moves.
4. Try Search, Like, Volume, Next / Previous, Shuffle, Repeat, the
   playlist tabs, and the recommendations box (like a track first).
5. To use your own music, see "Connecting your own music" below.

## How to use

- **Play:** click any track, or press Play.
- **Pause:** press Pause. Press Play again to resume that track from the
  start of its tone (demo behaviour).
- **Next / Previous:** moves within the current playlist. With Shuffle
  on, Next picks a different track at random. With Repeat on "one", the
  same track replays; on "all", it wraps to the start; with Repeat off,
  it stops at the end of the playlist.
- **Shuffle / Repeat:** the Shuffle button toggles random order;
  the Repeat button cycles off → all → one.
- **Recommendations:** like a track (♥) and the "Recommended for you"
  box suggests up to 3 tracks in the same genre. Click a suggestion
  to play it. Before you like anything, it shows more from the current
  playlist.
- **Search:** type in the search box — it searches all 50 tracks by
  title, artist and playlist. Clear to go back to the playlist view.
- **Like:** click ♡ on a track, or the Like button under the player.
  Liked tracks show ♥.
- **Volume:** drag the volume slider. It controls the demo tone volume.

## Connecting your own music

This is a starter template. A developer can adapt it in one of these ways:

1. **Your own audio files (simplest):** replace the demo tone code with a
   real `<audio>` element, and replace the `PLAYLISTS` entries with your
   own licensed audio files (for example MP3 files you own or have
   licensed). Keep the same track structure: title, artist, seconds.
2. **A licensed music API:** connect the player to a music provider you
   have a licence / account with, and load real track lists from that
   API. You must follow that provider's terms, and you must not present
   other people's music as your own.
3. **Your own recordings:** if you are a musician, this is a clean way to
   present your own tracks — replace the demo names with your tracks.

Do **not** add music you do not own or have a licence for, and do not
present this player as Spotify or as having Spotify's catalogue.

## Why Garland beats the big platforms — honestly

- **No account, no subscription.** Open the file and it plays. Spotify
  needs an account and a subscription for full features.
- **Yours to keep.** One file, yours to edit and run. No platform change
  takes a feature away overnight.
- **Simple and readable.** One HTML file, plain JavaScript, no build step,
  no framework to learn.
- **Cheap.** US$49 one-off, not a monthly fee.

We do **not** claim to beat Spotify on catalogue size, recommendations,
or streaming quality — Spotify has millions of tracks and we have 50 demo
tones, with a simple genre-match recommendations box, not a streaming
recommendation engine. Garland wins on being small, simple, ownable, and cheap for real
people who want their own player.

## Limits

- Demo / educational only. Test it with the demo tones first.
- No guarantee of sales, income, or results.
- The buyer must supply their own music files or licensed API access.
  No API key is included.
- No support beyond this README.
