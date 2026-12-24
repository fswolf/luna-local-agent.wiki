# Luna's documentation

Luna is a persistent-state agent manager: one harness running several
local models together ([what it runs on](parts)), with
memory and moods that carry on between sessions, heavy tooling, research,
and learning from its own turns. The companion, the assistant and the
streamer are personas on that same harness, picked with presets.

Everything the README only touches on, one subject per page, grouped the way the project is built: the harness first, the persona on top of it last.

### Getting started

- [Install](install): the installer, the model picked for your GPU, LM Studio or llama.cpp, the voice server, first run
- [Platforms](platforms): what works on Linux, macOS and Windows, what doesn't yet, and the plan to fix it
- [Models](models): which models work, what's been tested, graphics memory, quants, context, using your own
- [Fitting it to your model](tuning): what to set for your model's quant and context, what small models get wrong, why roleplay is mostly the agent file
- [What it runs on](parts): the six models (chat model, vision, embedding, reranker, speech to text, text to speech), what each costs, how to leave one out or move it, and how it scales from a 9B on your desktop to a 70B on a server
- [Configuration](configuration): the settings page and presets, config.json, changing settings live, logging
- [Controls and voice](controls): keys, voice modes, speech detection, barge-in, wake word
- [Speech servers](speech-servers): Kokoro, Pocket TTS and the others compared (speed, weight, languages, cloning), running Pocket TTS in Docker, voice ids and cloning clips

### The harness: memory, reasoning and learning

- [Memory](memory): facts, recall by meaning, the memory manager, conversation history
- [Knowledge](knowledge): your notes, manuals and PDFs as a searchable source
- [Reasoning](reasoning): thought log, token probabilities, adaptive thinking, introspection
- [Confidence and second looks](thinking): what the percentage means, what moves it, second looks for your model, ↻
- [Alternative replies](branching): branching a reply from a low-probability word, and the self-copy flag
- [Learning from past turns](learning): lessons, episodes, fact cleanup, calibration
- [Skills (recipes)](skills): saved steps of jobs that worked, and a walkthrough turning a script of yours into "check vm health"
- [Training walkthrough](training): step by step, in plain words: teaching it to say no, patches, styles and corpora, where to run them, what to type, how to tell it worked
- [Patches](patches) (experimental): collecting examples, training a patch (LoRA) for the chat model, on the model server too, loading it, changing models
- [Training on a corpus](corpus) (experimental): keep training the model on any text you choose (code, docs, books), as an adapter, merged into a new model, or every weight
- [The eval set](eval): your own history as a test: score a model, a patch or a setting on real moments, and compare runs item by item

### Projects, coding and jobs

- [Projects](projects): work that spans sessions, and background work on a folder while you're away, checked and committed step by step
- [Coding with Luna](coding): one coding job from start to finish: AGENTS.md, code navigation, plans, undo, the second look before done, and recipes from finished work
- [Scheduled jobs](jobs): unattended work on a timer, and a walkthrough copying a web server's backups to a NAS every week
- [Sysadmin](sysadmin): looking after your machines, scheduled checks, other boxes over SSH, helper scripts (health, backups, CVEs, updates, website security), from your phone

### Tools and research

- [Tool calling](tools): every tool, the built-in manual, turning them off, MCP servers
- [Files and commands](files): reading, writing with approval, allow-all, run_command
- [Web](web): search, research, reading pages
- [Asking a bigger model](ask): one question to Claude, Grok, ChatGPT or DeepSeek when you ask for it
- [Email](email): checking, reading and searching your inbox, sending with your OK
- [Vision](vision): looking at your screen, the webcam, noticing you're there
- [Offline library](library): Wikipedia and other reference books on your own disks through Kiwix, no internet needed

### Your day

- [Scheduling](scheduling): reminders, alarms, tasks and jobs side by side, and which to use
- [Reminders and alarms](reminders)
- [Calendar](calendar): Google Calendar, CalDAV, calcurse or any iCal feed: what's on, adding, changing and deleting events, and reminder offers
- [Weather](weather): now, today, tomorrow or the week, from Open-Meteo with no account or key; today's weather in the situation block
- [Lists](lists): shopping, to-do and any other, ticked off on your phone at the store
- [Offers](offers): things the watchers find (a full disk, a date coming up), offered as help

### Your house and devices

- [People in the house](people): who's talking, by voice or face, and their own memories
- [Who is talking](who): how every turn is matched to a person, and what changes for a guest
- [Home automation](home): Home Assistant on your own network, setup, what always asks, local devices
- [Home and devices](devices): Home Assistant, Jellyfin TVs, Meshtastic mesh radio
- [Jellyfin (TV remote)](jellyfin): play and control shows, movies and music on your TVs through your own Jellyfin server
- [Meshtastic (mesh radio)](mesh): read, search and send messages on a LoRa mesh, and talk to the agent from your handheld with no internet
- [Book reader](reader): your EPUB books read aloud at the PC or on a phone station, with bookmarks

### Talking to it from elsewhere

- [Relay stations](stations): talk from another room on a phone or tablet, with the [Android app](https://github.com/fswolf/luna-station-android) or in the browser
- [Stack-chan](stack-chan): an M5Stack Stack-chan robot as a station, with the line face on its screen
- [Station API](station-api): for app developers, what a station app sends and gets back
- [Stream chat](chat): pomf.tv, Twitch, YouTube and IRC, and what viewers can and can't reach

### Companion and portrait (optional)

- [The companion](companion): the whole companion side in one place - persona, every mood and the exact numbers, arousal and the grudge row, touches, gestures, sounds, settings, recipes
- [Moods](moods): the moods file, intensity, short reactions shown for a moment
- [Portrait](portrait): Live2D and VRM, looking and thinking
- [Gestures](gestures): how the avatar moves, and writing your own
- [Cards](cards): the avatar's look as a picture, to switch looks or share one
- [Textures](textures): new clothes, irises and skin for the 3D avatar from UV templates, through ComfyUI
- [Hologram fans](fans): Luna live on an HDMI or Holoscope WiFi fan
- [Music](music): plays songs from your music folder, detects what kind of music is playing, and the avatar dances to it
- [Games](games): chess, Minecraft, the text adventure library (Zork I to III, Starcross, Planetfall, The Hitchhiker's Guide), Vibe City, REALITI, Game Boy, unattended play
- [Toys (18+)](toys): Lovense, and 750+ devices of most brands through Buttplug.io (Intiface Central), driven during a roleplay with limits you set

### Extending it

- [Plugins](plugins): how they work, writing your own, scheduled jobs and Discord
- [Development](development): project structure, extras

---

## See inside it

<img width="1210" alt="Luna's web window: the chat on the left, with the replies in the middle, your messages on the left and the agent's notes in small yellow boxes on the right, beside the portrait reading a book in its room" src="https://raw.githubusercontent.com/fswolf/luna-local-agent/main/assets/web-ui.jpg" />

[Web UI](controls#chatting-in-the-browser): `./start_web.sh` for a window of its own with no terminal, or /chat beside the terminal. The same conversation either way, and the same header on every page: the logo opens the menu, Online shows the model and servers in use.

<img width="1210" alt="The live view: the reply streaming in, each word shaded by its probability" src="https://raw.githubusercontent.com/fswolf/luna-local-agent/main/assets/live-view.png" />

[Live](reasoning#watching-live-monitor) at 127.0.0.1:8792: the turn as it happens, newest on top, coloured by probability.

<img width="1210" alt="The thought viewer: every turn down the left, the selected one in full on the right" src="https://raw.githubusercontent.com/fswolf/luna-local-agent/main/assets/thought-viewer.png" />

[Thoughts](reasoning) at 127.0.0.1:8792/thoughts/: every turn kept, searchable, filterable by flags.

<img width="900" alt="The memory page, Long-term facts tab: the stored facts about you" src="https://raw.githubusercontent.com/fswolf/luna-local-agent/main/assets/memory-manager.png" />

[Memory](memory) at 127.0.0.1:8792/memory/: the stored facts about you, to edit, retire or delete.

<img width="1210" alt="The settings page: presets at the top, then each setting with a switch, slider or box" src="https://raw.githubusercontent.com/fswolf/luna-local-agent/main/assets/settings-page.png" />

[Settings](configuration#the-settings-page) at 127.0.0.1:8792/settings/: every setting, with search and presets.

---

## Everything it does

### Voice and senses

- Local speech recognition with Silero voice detection
- Local language model with tool calling
- Local text-to-speech via a shared Kokoro server, or ElevenLabs voices if you'd rather ([install](install#or-elevenlabs))
- Streaming replies: speech starts while the rest is still being generated
- Barge-in: interrupt the speech mid-sentence
- Optional: with an omni model on llama.cpp, the model gets the recording as well as the words, so tone comes through ([controls](controls#hearing-how-you-said-it-optional))
- Optional wake word, so open mode needs no keypress
- Optional vision: the model can read what's on your screen, and take webcam pictures when you switch it on
- [Presence](vision#presence-detecting-youre-there): detects you at the desk, greets you when you come back, points the avatar's gaze at you, and goes quiet in an empty room
- Three push-to-talk modes, including hands free

### Memory, reasoning and learning

- Long-term memory the model writes, corrects and forgets
- A short [profile](memory#profiles) of you, and of each known person, always in the prompt
- [Conclusions](memory#conclusions) drawn from reading back your conversations during idle time, each marked said or inferred, with the exchanges behind it
- Permanent SQLite fact store that retires what stops being true, with a browser editor
- Searchable archive of every conversation, which pruning never deletes
- Duplicate and contradicting facts merged or retired, never deleted
- Reasoning kept per turn, with token probabilities, review flags and a browser viewer
- Adaptive thinking: when an answer comes out shaky, the question is asked again and the answer most replies agree on wins
- A grounding check: specifics stated with no tool, memory or message behind them get flagged, and said with a hedge
- Hedges when token probabilities are low on a specific
- Lessons from logged mistakes, written during idle time and added to later prompts
- Notes on every conversation, and a greeting that picks up where you left off
- Recipes: the steps of jobs that went right, saved and brought back when a similar job comes up
- A live situation block each turn: your focused window, music, machine load, what's running, what the avatar is holding
- Follow-through: when a reply says it will check something and stops, the model is sent back to do it; when it says it's done or works and the tool results say otherwise, it's sent back to do it or say so

### Projects, coding and jobs

- Ongoing projects that carry across sessions: what was tried, what was found, what's next
- [Background work](projects#background-work): a project worked on while you're away, one small checked step at a time, each committed to git and undone if it breaks the check
- Checks every written script for syntax errors, without running it
- Unattended scheduled jobs, approved once, with writes fenced to folders you pick
- Remote access from Discord for the owner only, off until you switch it on, with approvals answered right in the chat

### Tools and research

- Writes and edits your files, with every change approved on screen first
- Runs shell commands and opens apps, each one approved first
- Read, write and execute permissions you set from the tools pane: allow, ask or off
- A tools pane showing what each schema costs, and switches to turn them off; a fresh install starts with the far-reaching ones off
- Web search the model reaches for on its own
- Researches properly: reads the top pages in one go and keeps the parts that answer the question
- [Asks a bigger model](ask), Claude, Grok, ChatGPT or DeepSeek, when you ask for it ("ask your big brother..."), and passes the answer on in the persona's words
- Looks things up in an [offline library](library) (Wikipedia and more, through Kiwix) when the internet is down or you'd rather keep it home
- Built-in manual: ask how to do something and the model looks it up and gives the exact command

### Your day

- Reminders in plain language, with repeats, retry and DST-safe schedules
- Your calendars (Google Calendar, CalDAV, calcurse, any iCal feed): read, and written to once connected
- Alarms that ring, nag and snooze until you're actually up
- [Offers from watchers](offers), like a disk filling up or a birthday coming: acts only if you say yes

### Your house and devices

- [People in the house](people): identifies who's talking by voice or face, and keeps each person's memories separate
- Runs your [smart home](home) through a Home Assistant on your own network, locks and garage doors always asking first
- Works your TVs through your own [Jellyfin](jellyfin) server: "play the next episode of Frieren on the Samsung TV", pause, seek, volume, subtitles
- [Reads your books aloud](reader): EPUBs from your own folder, a chapter at a time, at the PC or on your phone, each with its own bookmark
- [Relay stations](stations): talk from another room through an old phone or tablet, no extra hardware, or a [Stack-chan](stack-chan) robot

### Companion and portrait

- Configurable AI personality, and moods that shift with the clock and the session
- An animated portrait that looks at your terminal and shows when the model is generating
- Live on a [hologram fan](fans): streamed over WiFi to a Holoscope fan, or on any HDMI fan
- Plays Minecraft: joins your world, works towards a goal, asks when something's unclear
- Plays a library of classic text adventures (Zork I to III, Starcross, Planetfall, The Hitchhiker's Guide, or any Z-machine game you drop in `games/`), unattended or with you calling the moves ([games](games#text-adventures))
- Plays mayor in Vibe City, building the town in your open game window while you watch
- Plays chess against you on a board page, saying a sentence or two about each move
- Plays a resident in a REALITI city of AI agents, walking, talking and keeping notes
- Plays Game Boy games you own through an emulator, from screenshots; Pokemon Red and Blue and The Final Fantasy Legend are also read out as text ([games](games#game-boy))
- Drives adult toys (18+) during a roleplay: Lovense, and most other brands through Buttplug.io and Intiface Central, with limits you set and a stop that never goes through the model ([toys](toys))

### Setup and diagnostics

- Every setting on one page in your browser (or the terminal), with search and presets, most applied without a restart
- An installer that picks the model for your graphics card, counting what else shares it, and a first start that asks your name
- Rotating debug log that records decisions, not just errors
- Diagnostics for the things that fail quietly: tool selection, prompt size, scrolling
- Themeable full-screen terminal interface
- Cross-platform architecture
