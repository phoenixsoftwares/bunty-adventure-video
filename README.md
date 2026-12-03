# Bunty & Bubly — बंटी बबली और खज़ाना! 🗺️

A Hindi, Pixar-style 3D animated cartoon series for kids, made with AI tools.
This repo holds the **story, prompts and dialogue** for every scene. The images, videos and audio are not stored here (see [What's not in this repo](#whats-not-in-this-repo)).

## ▶️ Watch

**Episode 1: जंगल का जादुई संदूक (The Jungle Chest)**
https://youtu.be/I8GjwblOo58

> Bunty and Bubly's plane breaks down over the jungle! Bunty saves his friend with a parachute, and together they find an old temple, solve a riddle, and discover a treasure map.

## 👦🐷 Characters

| Character | Description |
|---|---|
| **Bunty (बंटी)** | A chubby, cheerful little boy with a denim cap, a red tilak, a pink tiger-print tank top and denim shorts. Small but brave, and always has a plan. |
| **Bubly (बबली)** | A round pink pig girl in a safari hat, olive vest and boots. Dressed like a jungle expert, but scared of everything. Dramatic, and always hungry. |
| **Copycat monkey** | A cheeky monkey who copies everyone and steals Bubly's chips. He returns in Episode 2. |

## 📁 Project Structure

```
.
├── story.md                  # Full Episode 1 script: 29 shots, timings, English + Hindi dialogue
├── hindi_dialogues.md        # Every Hindi line in order (also used for ElevenLabs)
├── characters/               # Character sheets (images, not in repo)
├── assets/                   # One folder per prop, animal or location
│   └── <asset>/
│       ├── prompt.md         # Image prompt, readable version
│       └── image_prompt.json # Image prompt, JSON version
├── scenes/                   # 10 scenes → 29 shots
│   └── scene-N/
│       ├── details.md        # Scene overview: shots, music, assets
│       ├── video_prompt.json # All shot prompts for the scene, in order
│       └── scene-NX/
│           ├── details.md          # Camera, action, dialogue, sound, continuity
│           ├── hindi_dialogue.md   # Hindi lines with Roman spelling and meaning
│           └── video_prompt.json   # Ready-to-paste video prompt (Hindi dialogue + lip-sync)
└── shorts/                   # 15-second vertical YouTube Shorts
    └── short-N-<name>/
        ├── details.md
        └── video_prompt.json
```

## 🎬 Episode 1 at a Glance

**Runtime:** about 4 min 03 sec, in 10 scenes and 29 shots of 7–14 seconds each.

| # | Scene | Time |
|---|---|---|
| 1 | Up in the Sky | 0:00 – 0:31 |
| 2 | Uh-Oh! | 0:31 – 0:56 |
| 3 | Bunty the Hero | 0:56 – 1:28 |
| 4 | The Not-So-Soft Landing | 1:28 – 1:59 |
| 5 | Lost in the Jungle | 1:59 – 2:23 |
| 6 | The Old Building | 2:23 – 2:38 |
| 7 | The Wooden Chest | 2:38 – 2:57 |
| 8 | Guess the Puzzle! | 2:57 – 3:25 |
| 9 | The Treasure Map! | 3:25 – 3:49 |
| 10 | To Be Continued… | 3:49 – 4:03 |

These are the planned times. The edited video may differ by a few seconds.

## 🛠️ Workflow

1. **Story:** write the script in `story.md` and split it into short shots.
2. **Characters and assets:** make the images from `assets/*/prompt.md` or `image_prompt.json`. Keep the props on a plain grey background so they're easy to reuse.
3. **Video clips:** for each shot, open `scenes/scene-N/scene-NX/video_prompt.json`:
   - Use **Google Flow → Omni Flash**, with the length set to the shot's `duration_seconds`.
   - Upload the files listed in `reference_images` as references.
   - Paste the `prompt`. If the Hindi comes out wrong, use `prompt_roman_backup` instead.
4. **Voices:** the Hindi dialogue is inside each prompt, so the characters speak with lip-sync. ElevenLabs is the backup, using `hindi_dialogue.md`.
5. **Editing:** join the shots in order, add music and sound effects, and add the riddle text in Shot 7B.
6. **Upload:** mark the video **"Made for Kids"** on YouTube.

### Rules every prompt follows
- Pixar-style 3D, bright, funny and kid-safe.
- Hindi dialogue only, no English speech.
- No watermark, logo or subtitles.
- The same character look everywhere: clean → muddy after the splash in Shot 4B → dried mud spots from Scene 5 onward.

## 📱 Shorts

| Short | Idea |
|---|---|
| `short-1-paheli-challenge` | Bunty asks a riddle, Bubly guesses "समोसा!", then both answer "हाथी!" |
| `short-2-parachute-rescue` | The plane breaks down, Bunty yells "इमरजेंसी!", and POOF, the parachute opens |

Both end with a 2-second card: **"पूरा एपिसोड देखें 👉 चैनल पर!"** ("Watch the full episode 👉 on the channel!")

## 🚫 What's Not in This Repo

`.gitignore` keeps only `.md` and `.json` files. These stay on the creator's computer:
- images (`.png`, `.jpg`): character sheets, assets, thumbnails
- videos (`.mp4`): shot clips and the final episode
- audio (`.mp3`): ElevenLabs voice lines
- Shotcut editing projects (`.mlt`), plus the `output/` and `temp/` folders

## 🔜 Next

**Episode 2: नक्शे के पीछे-पीछे! (Follow the Map!)** Bunty and Bubly follow the map past the waterfall and the monkey-head mountain, and the copycat monkey is following them…
