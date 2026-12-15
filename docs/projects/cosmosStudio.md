---
title: cosmosStudio
description: A channel-agnostic short-form video studio — clone it, drop in a script, and ship a channel using Remotion, AI image-to-video, and open-source voices locally.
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

That took me to [Remotion](https://www.remotion.dev/). Spent a weekend on it, learned keyframe-based animation, and drew a rigged character in [Figma](https://www.figma.com/) — split into separate limbs and joints so Remotion can animate each pose cleanly over time. That became the first series — 45-second Bhagavad Gita verse explainers with a rigged narrator doing poses while the Sanskrit verse and English translation slide through. No GPU per clip, fully deterministic, re-renderable forever.

![cosmosStudio dashboard — channels sidebar, episodes grid, system health pill](/img/cosmosStudio/dashboard.png)

The puppet moved. Now it needed to speak. [ElevenLabs](https://elevenlabs.io/) was the obvious pick — the quality is there — but paid, and I wanted something I could ship inside a cloneable repo. So I ended up in open-source TTS land for way longer than I expected:

- **[F5-TTS](https://github.com/SWivid/F5-TTS)** clones a voice from a short reference clip and handles Sanskrit slokas well because it copies cadence naturally, though it falls flat on emotion — one tone, one feel.
- **[Parler](https://huggingface.co/ai4bharat/indic-parler-tts)** was the opposite — you give it a description of how to speak a line and it actually *performs* it, with named Indian-English voices that each have their own character. It's slower to generate, so I cache it, and it gave me the warmth I needed.
- **[Kokoro](https://huggingface.co/hexgrad/Kokoro-82M)** sits between the two: fast, dozens of voices, clean output, lighter on emotional range.

Each channel now picks its narrator and tone bank in config, so changing how a story sounds doesn't mean touching code. Voice is still the one piece where every new channel needs real fine-tuning — everything else can be a config file; voices have to be auditioned.

Rigged illustrations plus a good narrator got the first batch shipped, but honestly I wasn't satisfied with the output — flat puppets only go so far. I wanted painted scenes, depth, and real cinematic motion, things a drawn puppet just can't do. [Higgsfield](https://higgsfield.ai/) was there, again paid and closed. So back to open source. I found **[mflux](https://github.com/mflux-community/mflux)** to run [FLUX.2 Klein](https://huggingface.co/black-forest-labs/FLUX.2-klein) locally on [Apple Silicon](https://github.com/ml-explore/mlx) (about 30 seconds per vertical keyframe) and **[ltx-2-mlx](https://github.com/dgrauet/ltx-2-mlx)**, an MLX port of [Lightricks' LTX-2.3](https://github.com/Lightricks/LTX-Video) that turns each keyframe into a short animated clip in a few minutes right on the laptop.

![Image Studio tab — mflux keyframe generation, local on Apple Silicon](/img/cosmosStudio/image-studio.png)

Put together, the new flow became: generate the scene keyframes → animate each keyframe into a short video clip → stitch them together with narration, music, and captions. The first test on that stack was a Hanuman story. Character consistency was the piece I almost missed — text-only prompts gave me a different-looking Hanuman in every shot, which you'd expect. Fixed it by repeating the same core character details across scene prompts and feeding canonical reference images straight into the video step.

![Hanuman scene keyframe — FLUX.2 Klein, generated locally](/img/cosmosStudio/hanuman-scene.png)

Everything above wraps into one automated loop — same input, same mp4, every time:

1. **Write the story** as scenes and spoken narration.
2. **Generate the voiceover** with word-level timestamps synced via [Whisper](https://github.com/openai/whisper).
3. **Mix music and sound effects** timed to scene cuts and balanced automatically for Shorts/Reels.
4. **Render the visuals** — either rigged SVG puppets in Remotion or local AI video clips.
5. **Stitch the final vertical short** with synced captions and an outro.

One command runs the whole pipeline from start to finish, and `./run.sh web` opens a [FastAPI](https://fastapi.tiangolo.com/) dashboard where you can scaffold channels, generate keyframes, audition voices, and watch pipeline stages progress live.

![System health drawer — local tools and downloaded models status](/img/cosmosStudio/system-health.png)

If you're curious how the output actually looks, the videos are on [YouTube](https://www.youtube.com/@cosmicRitham) and [Instagram](https://www.instagram.com/cosmic.ritham/) — Do support us if you like what we're making ❤️.

- For more information on the project refer :- https://github.com/kalyanramchimmili/cosmosStudio
