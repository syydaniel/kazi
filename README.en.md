# kazi (卡字)

The picture moves on the word being spoken.

[中文](README.md) · More films: [Bilibili](https://space.bilibili.com/437321627) · Style gallery: [awesome-code-animation](https://github.com/syydaniel/awesome-code-animation)

Explainer animations made by an AI often feel slightly off, and it's rarely the drawing. The AI can't hear the narration. It has no idea at which second "grow" is spoken, so it guesses.

Beat-synced edits cut on the drum. I wanted explainers to cut on the word, so kazi does things in the other order: record the voice first, work out when every character is spoken, then write the animation against that table.

It ended up covering the rest of the job too, from the script to the cover image. For picking a look, there's the [style gallery](https://github.com/syydaniel/awesome-code-animation).

> The docs are written in Chinese, because the method is tuned for Chinese narration (one keyword per sentence, character-level timing). The tools and the timing rules work for any language the aligner supports.

## With and without

A 39-second Chinese narration about the eight planets (nine keywords), built twice by each model in Claude Code (Opus and Sonnet), once without the skill and once with it:

| | without kazi | with kazi |
|---|---|---|
| Opus | 1 / 9 | 9 / 9 |
| Sonnet | 0 / 9 | 9 / 9 |

Without it, the planets were all correct, just early. Jupiter would be sitting in the middle of the screen a second before anyone said its name.

With an English narration it went differently. Opus still got 9 / 9 with the skill (5 / 9 without), but Sonnet got 1 / 9 with it and 2 / 9 without: it read the instructions, then skipped the alignment and checking steps. My docs were partly to blame: the moves they suggested were long and fast at the start, so most of the motion was over before the word began. I fixed the docs in December. These numbers are from before that, and I haven't rerun the test.

One run per cell in both tests. The videos and the method are in [bench/](bench/README.md).

## Six steps

1. **Script**: write for the ear, one keyword per sentence.
2. **Voice**: clone your voice, generate each line four times, let another model listen back, keep the best take.
3. **Timing**: forced alignment gives every character a start and end time.
4. **Picture**: animate the verb. Motions land 3 frames before the keyword.
5. **Sound**: music ducks under the narration; sound effects are read from the animation cues.
6. **Check and publish**: measure keyword hits, black frames, flashes, loudness; prepare title, cover, description.

The assistant pauses four times (script, voice, sample, final) for your approval, unless you tell it not to.

## Install

```bash
git clone https://github.com/syydaniel/kazi ~/.claude/skills/kazi
cd ~/.claude/skills/kazi
pip install -r tools/requirements.txt
python tools/doctor.py
```

Other assistants that support skills: put the folder in their skills directory under the name `kazi`. Only Claude Code has been tested.

## Models and tools

Models are downloaded once, then everything runs locally:

| Purpose | Default |
|---|---|
| Voice cloning | Qwen3-TTS 1.7B Base (MLX) |
| Listen-back scoring | Whisper large-v3-turbo (MLX) |
| Forced alignment | Qwen3-ForcedAligner 0.6B |
| Music | ACE-Step 1.5 (install it yourself; short how-to at the top of docs/05b, in Chinese) |
| Picture | Remotion 4 (`starter/`), or anything else |
| Check and mix | ffmpeg, `tools/kazi_check.py`, `tools/mix.py` |
| 4K and HDR | Remotion at 2× scale; x265, dovi_tool and MP4Box for Dolby Vision 8.4 |

Remotion is free for individuals and small teams; companies should check its license. Each model is used under its own license.

## Known limits

1. Voice and alignment are only tested on Apple Silicon Macs. Windows is untested; `tools/doctor.py` prints workarounds. Picture, check and mix are cross-platform.
2. Making four takes per line is slow: about 15 seconds per line on an Apple Silicon Mac, so a 15-minute film with 150 lines takes 30 to 40 minutes to voice, and several times longer if another model is using the GPU at the same time.
3. The keyword-hit rate only tells you whether the motion lined up. You still have to judge how it looks.

## License

Code (`tools/`, `starter/`, `bench/*.py`): [MIT](LICENSE). Docs (`SKILL.md`, `docs/`, READMEs) and bench media: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
