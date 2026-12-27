# HEART Skills

**A character, a shot list and a local film kit.** Three independent agent skills take a short film from its first silhouette to a vertical MP4. Use one on its own or pass the same character and camera notes through all three.

[Try the example](#the-letter) · [Set up](#set-up) · [Check the package](#check-the-package)

| Stage | Skill | What you get |
|---|---|---|
| 01 · Design | [Character Design](heart-character-design.md) · [Download](https://github.com/moeeinam/heart-skills/raw/refs/heads/main/heart-character-design.zip) | A versioned character sheet with four views, a palette and review notes |
| 02 · Plan | [Storyboard](heart-storyboard.md) · [Download](https://github.com/moeeinam/heart-skills/raw/refs/heads/main/heart-storyboard.zip) | A timed shot list with checks for gaps, overlaps and changes between cuts |
| 03 · Render | [Movie Director](movie-director.md) · [Download](https://github.com/moeeinam/heart-skills/raw/refs/heads/main/movie-director.zip) | A WebGL2 scene, local sound effects and a 1080 × 1920 MP4 export at 60 fps |

[Download all three skills and the test suite](https://github.com/moeeinam/heart-skills/raw/refs/heads/main/heart-skills.zip) · [SHA-256 checksums](SHA256SUMS)

Each skill page includes its instructions and expandable source files. Download an individual ZIP for a single skill or extract the complete kit for the commands below.

## The Letter

A courier steps on a stray envelope. The address is on the door beside her.

Try these prompts in order. The first two steps work without a GPU. The example uses a mustard coat, a square indigo satchel on the left hip and teal boots. Keep those details consistent even in the close shots.

> **Character Design** — Create Nori, a courier on a wet street. Give her a mustard raincoat, a square indigo satchel on her left hip and teal boots. Return a four-view brief for NORI v1. Leave unseen views pending review.

> **Storyboard** — Plan a nine-second vertical film with NORI v1. A boot catches a letter, Nori reads it, then posts it through the matching door. Track her right hand across the cuts. Give me integer millisecond timing and one sound cue for each shot.

> **Movie Director** — Use the reviewed character and board for The Letter. Show a wet curb, the address and the brass flap. Keep it wordless. Use only wind, paper and the click of the flap. Inspect the contact sheet and export a local MP4.

| Time | Picture | Cut point |
|---|---|---|
| 0.0–2.5 s | Track right at curb height | Boot pins the envelope |
| 2.5–5.5 s | Look down over the open satchel | Right hand holds the letter |
| 5.5–9.0 s | Pull back from the letter slot | The brass flap settles |

Inspect the [character JSON](heart-character-design.md#source-files) and [shot JSON](heart-storyboard.md#source-files). These are planning examples. An agent still needs to translate the board into scene code and inspect the resulting frames.

## Set up

1. Extract `heart-skills.zip` into a fresh directory. Copy each complete skill folder from `skills/` into your agent's skill directory. Keep the folder name and every subdirectory. Existing installations may contain local changes, so compare versions before replacing them.
2. Reload skills in your agent and select one by name. Open a new project directory for each film.
3. For the planning checks, use Python 3.10 or later. Raster inspection optionally uses Pillow. Movie Director needs Node.js 22 or later, a Chromium browser with WebGL2 and floating-point textures, and FFmpeg with libx264 and AAC. A hardware GPU is recommended.

### Preview a scene

From the extracted kit root, create a fresh project and check its graphics support.

```sh
node skills/movie-director/scripts/new.mjs paper-run
node paper-run/film.mjs doctor
```

If that name already exists, use the new path printed by the first command. Set `MOVIE_CHROME` and `FFMPEG_PATH` to executable paths if discovery fails.

Copy `movie.js` and `sound.json` from either the [person](movie-director.md#source-files) or [creature](movie-director.md#source-files) example into the new folder for a smoke test. These are separate demo scenes. Review scene code before running it.

```sh
node paper-run/film.mjs preview 0.5 2 4.5
node paper-run/film.mjs check
```

Inspect `paper-run/preview/sheet.png` before committing time to a full render. For original work, see the [scene API](movie-director.md#source-files) and [lighting and motion notes](movie-director.md#source-files).

```sh
node paper-run/film.mjs export cut-01.mp4
node paper-run/film.mjs look cut-01.mp4
```

The renderer launches a temporary browser profile and connects over loopback. Keep the generated `preview` and `_export` directories dedicated to the tool. A rerun can reuse completed segments. Use a fresh output name after each completed export. Check the audio track and review playback before handoff.

## Check the package

Run the offline suite with Python and Node.js. It exercises both planning tools, creates temporary projects, checks script syntax and renders a short stereo sound sample from each demo. It does not open a browser or render video.

```sh
python -B verify.py
```

To check a specific board, replace the example path with your plan.

```sh
python -B skills/heart-storyboard/scripts/advanced.py skills/heart-storyboard/assets/advanced-example.json
```

| Plan result | Exit | Next step |
|---|---|---|
| `PLAN_VALID` | 0 | Review the visual result and timing |
| `REVIEW_REQUIRED` | 1 | Resolve the named blockers. All four example character views intentionally start pending. |
| `INVALID` | 2 | Correct the input and rerun |

The separate `check.py` scripts evaluate a delivery checklist. Keep unreviewed items marked `NOT_RUN`. A successful structural check cannot establish visual quality, rights or approval.
