# Music Studio: downloads

Get the latest installer from the [Releases page](https://github.com/jestsayin96/music-studio-releases/releases/latest). Windows may show a SmartScreen warning because the app is not code-signed yet: choose **More info, then Run anyway**.

Made by JestSayin96: https://twitch.tv/jestsayin96

---

# Music Studio: getting started

Music Studio makes full songs with AI on your own PC. It also runs a Twitch AI radio, a chat bot, voice control, a game Sound Maker, voice lines and stem splitting. Everything runs on your PC; nothing you make is uploaded unless you turn on the optional second-PC sync.

## What you need
- Windows 10 or 11 and about 30 GB of free disk space.
- A graphics card: NVIDIA (RTX or GTX) or AMD Radeon RX. 6 GB of video memory works (it uses Fast mode); 8 GB or more can use Best mode.
- [Git for Windows](https://git-scm.com) and [Python 3.12](https://www.python.org) (exactly 3.12, not newer). Both are free. The app checks and tells you if one is missing.
- An internet connection for the first install.
- Optional, only for the Sound Maker: a free [Hugging Face](https://huggingface.co) account with a Read token, and the free Stability AI registration for Stable Audio Open. Songs do not need either.

## Install
1. Download `Music-Studio-Setup-<version>.exe` from the latest release.
2. Run it. Windows may say "Unknown publisher" because the installer is not code-signed yet: choose **More info**, then **Run anyway**.
3. Open Music Studio. The welcome tour starts by itself; the **Tour** button in the side bar replays it.

## First run (once)
1. On the **Create** page press **Install the music engine**. It downloads about 7 GB of engine and, at the same time, about 10 GB of music models. Expect 15 to 40 minutes. You can keep using the app, and a dropped connection resumes by itself. A free Hugging Face token makes the model download faster but is not required.
2. When the page says the engine and models are installed, type what you want (or pick a genre) and press **Make song**. A 60 second song takes about 3 to 4 minutes on a 6 GB card.
3. Press **Health** in the side bar any time. It shows what is installed, what is missing and how to fix it, and lists the folders the app uses.

## The main pages
- **Create**: make songs, blend two genres, fix one part, make game loops, split into stems, find your saved songs.
- **Radio**: a non-stop show from song ideas (yours, chat's or spoken), Overnight batch, Twitch chat bot, voice control, playlists, game mode.
- **Sounds**: game sound effects, the AI Sound Maker and voice lines (28 voices, cleared for commercial use).
- **DJ** and **Studio**: decks, crossfader, sequencer and synth.
- **Health**, **Tour**, **Support** and **Aa** (theme and text size) are in the side bar.

## Optional setups
- **Sound Maker**: Sounds page, press **Download the sound model** (about 5 GB). Create a free Hugging Face Read token, agree to the Stable Audio Open terms on its page, and paste the token into the app once. The app tells you in plain words if the token is missing, wrong, or the Agree was not pressed.
- **Twitch chat bot**: Radio, Twitch and chat bot has a step-by-step sign-in guide. Viewers tag the bot (there are no `!` commands).
- **Voice control**: Radio, Voice control. Install the speech engine once, pick your microphone and press Start listening. The talk key is off until you choose one: click its box and press the keys you want.
- **Two computers**: make songs on one PC and play them on the other. Sign in to GitHub on both PCs (`gh auth login`), make a private repo, type it in Radio, Second PC on both. Tick "Send radio and batch songs to GitHub as they finish" on the maker PC and "Fetch new songs every 10 minutes" on the stream PC. Only songs the radio or the Overnight batch made are sent.

## Uninstalling
The Windows uninstaller asks whether to also remove the downloaded engine and models (about 16 to 22 GB). Choose No if you plan to install again. The **Remove the music engine and models** button on the Create page does the same any time. Your songs, kept sounds and settings are never removed.

## If something goes wrong
- "I need Git or Python": install them from the links above, restart Music Studio and press Install the music engine again.
- The first song is stuck or failed: open Health. If it says the music models are not fully downloaded, press Make song again; it continues where it stopped.
- The Sound Maker download says the token was not accepted: check you copied all of it (it starts with `hf_`) and that it is a Read token.
- Press **Make a problem report** on the Radio page. It saves a text file with recent messages and never includes passwords or tokens.
- Twitch: [twitch.tv/jestsayin96](https://www.twitch.tv/jestsayin96)

## Licences
The AI parts run on your PC under their own licences (ACE-Step MIT, Stable Audio Open under the Stability AI Community License, Piper, Whisper, Demucs, Ollama). See `THIRD_PARTY_NOTICES.md` in the install folder. AI songs may not be protected by copyright; you are responsible for what you publish.
