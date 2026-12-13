---
title: cosmosStudio
description: A channel-agnostic AI short-form video studio — one repo you clone, drop in content, and ship a channel. Hybrid Remotion + LTX image-to-video + open-source voices, all local on Apple Silicon.
tags: [Remotion, LTX-2, FLUX.2, MLX, mflux, Parler, Kokoro, F5-TTS, Apple Silicon, FastAPI, Python]
---

<p align="center">
  <img src="/img/cosmosStudio/logo.svg" width="140" alt="cosmosStudio logo" />
</p>

# cosmosStudio

A channel-agnostic short-form video studio I've been building — one repo, you clone it, drop in content, ship a channel. Source lives in [the repo](https://github.com/kalyanramchimmili/cosmosStudio). You can see what it actually ships over at [@cosmicRitham on YouTube](https://www.youtube.com/@cosmicRitham) and [@cosmic.ritham on Instagram](https://www.instagram.com/cosmic.ritham/).

## How it started

Me and some friends wanted to post AI-made videos on YouTube. They were more interested in the content side; I was more interested in the code. I wanted to figure out how to actually ship a video end-to-end without paying a different SaaS for every step.

The constraint I set for myself was **deterministic output** — same input, same video, every time. Which meant no LLMs in the render loop, no "regenerate until it looks okay."

Started by picking a PNG, overlaid a voice track, added captions, called it a short. That ships a video but it reads like a slideshow — nothing moves, nothing cuts, nothing feels *made*. So the first real decision was to make the frame actually move.

That took me to [Remotion](https://www.remotion.dev/). Spent a weekend on it, learned keyframe-based animation, drew a rigged character in [Figma](https://www.figma.com/) — a body split into named joint groups (`head`, `torso`, `upper_arm_R/L`, `forearm_R/L`, `upper_leg_R/L`, `lower_leg_R/L`) with pivot points stored in a small JSON. Remotion reads the pivots and animates each joint over time. That became the first channel — 45-second Bhagavad Gita verse explainers with a rigged narrator doing poses while the Sanskrit and English translation slide through. No GPU per clip, fully deterministic, re-renderable forever.

![cosmosStudio dashboard — channels sidebar, episodes grid, system health pill](/img/cosmosStudio/dashboard.png)

The puppet moved. Now it needed to speak. [ElevenLabs](https://elevenlabs.io/) was the obvious pick — the quality is there — but paid, and I wanted something I could ship inside a cloneable repo. So I ended up in open-source TTS land for way longer than I expected. **[F5-TTS](https://github.com/SWivid/F5-TTS)** clones a voice from a 10–15 second reference WAV and is great for Sanskrit slokas because it copies cadence beautifully, but it falls flat on emotion — one tone, one feel. **[Parler](https://huggingface.co/ai4bharat/indic-parler-tts)** was the opposite — you condition it on a text description of the delivery ("He speaks warmly, slightly expressive, at a moderate pace") and it actually *performs* the line, with named Indian-English speakers each having their own character. It's slow — about 15 seconds per sentence on an M4 Pro — but it gave me the one thing I needed. **[Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)** sits between the two: fast CPU inference, dozens of voices, clean output, less emotional range. Each channel now picks its narrator and tone bank in its config, and the script references a tone like `{warm}` or `{hushed}` before a sentence to switch the delivery. Voice is still the one piece where every new channel needs real fine-tuning — everything else can be a config file; voices have to be auditioned.

Rigged SVGs plus a good narrator took one channel a long way. But the moment I wanted a second one — mythology — puppets didn't cut it. Those stories need backgrounds, cinematic shots, things a drawn puppet can't do. [Higgsfield](https://higgsfield.ai/) was there, again paid and closed. So back to open source. I found **[mflux](https://github.com/mflux-community/mflux)** — an MLX port of [FLUX.2 Klein](https://huggingface.co/black-forest-labs/FLUX.2-klein) that runs image generation locally on [Apple Silicon](https://github.com/ml-explore/mlx), ~30 seconds per 9:16 keyframe at q8, ~9 GB peak Metal memory — and **[ltx-2-mlx](https://github.com/dgrauet/ltx-2-mlx)**, a community MLX port of [Lightricks' LTX-2.3 video model](https://github.com/Lightricks/LTX-Video) that does image-to-video in ~2–3 minutes per 4-second clip on the same machine.

![Image Studio tab — mflux keyframe generation, local on Apple Silicon](/img/cosmosStudio/image-studio.png)

Put together, the flow for the mythology channel became: FLUX.2 Klein generates 5 keyframe PNGs → each PNG becomes the `--image` seed for LTX → 5 short clips → ffmpeg concat with the narration. The first episode on that stack is a Hanuman mythology short. Character consistency was the piece I almost missed — text-only generation gave me a different-looking Hanuman every seed, which you'd expect. Fixed it by reusing the same character-anchor description in every scene's prompt, and later by pinning a canonical character PNG and passing it as `--image` on every clip.

![Hanuman scene keyframe — FLUX.2 Klein 4B q8, generated locally](/img/cosmosStudio/hanuman-scene.png)

Everything above wraps into one pipeline that runs end to end from a single command — same input, same mp4, every time:

```text
authored.yaml + recipe.json
  → bin/regen-voice.py    (Parler / Kokoro / F5 → voice.wav + Whisper word timings)   # https://github.com/openai/whisper
  → bin/mix-audio.py      (resolves cue strings → recipe times, music bed, SFX, -14 LUFS)
  → bin/gen-clips.py      (mflux keyframes + ltx-2-mlx clips for AI channels)
  → npx remotion render   (composites captions, overlays, rigged characters)
  → ffmpeg                (faststart remux + outro + teaser → final mp4)              # https://ffmpeg.org
```

`./run.sh <episode-id>` does the whole thing. `./run.sh web` opens a [FastAPI](https://fastapi.tiangolo.com/) dashboard where you can scaffold channels, generate keyframes, audition voices, and watch pipeline runs step through in GitLab-style stage pills.

![System health drawer — M4 Pro machine specs, tools on PATH, HF model cache](/img/cosmosStudio/system-health.png)

If you're curious how the output actually looks, the videos are on [YouTube](https://www.youtube.com/@cosmicRitham) and [Instagram](https://www.instagram.com/cosmic.ritham/) — Do support us if you like what we're making ❤️.

- For more information on the project refer :- https://github.com/kalyanramchimmili/cosmosStudio
