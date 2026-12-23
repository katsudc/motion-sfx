# Motion SFX

[![Validation](https://github.com/katsudc/motion-sfx/actions/workflows/validate.yml/badge.svg)](https://github.com/katsudc/motion-sfx/actions/workflows/validate.yml)

[![Release](https://img.shields.io/github/v/release/katsudc/motion-sfx)](https://github.com/katsudc/motion-sfx/releases/latest) [![Stars](https://img.shields.io/github/stars/katsudc/motion-sfx)](https://github.com/katsudc/motion-sfx/stargazers)

414 categorized sound effects and a music-first sound design skill for Claude Code, Remotion and other coding agents. Search locally, plan precise cue timings, and keep your edit focused on the music.

**414 WAV assets · 14 categories · 48 kHz / 24 bit**

This is an audio toolkit, not a video generator. It does not include real Discord/Netflix/Spotify notifications, commercial music, or premium-quality guarantees.

## Showcase / Made with AI

<div align="center">
<p><strong>Featured — Spotify</strong></p>
<video src="https://github.com/user-attachments/assets/bd5081b6-2da0-4015-9dd9-ae18a1c44615" width="800" controls></video>
</div>

<table>
<tr>
<td width="50%" align="center">
<strong>Instagram — Bir Kare Yeter</strong><br>
<video src="https://github.com/user-attachments/assets/35b5d07b-0aa6-4990-a08f-1776b0a6986d" width="400" controls></video>
</td>
<td width="50%" align="center">
<strong>Claude Code</strong><br>
<video src="https://github.com/user-attachments/assets/1b94ba6a-6c88-4b05-bf50-bb4bfc3b449e" width="400" controls></video>
</td>
</tr>
</table>

**Publication note:** These videos are shared exactly as supplied, with no additional revisions, re-editing, audio changes or re-encoding for this publication. This describes the published files, not a claim that their entire production histories contained no revisions.

These are creator-submitted showcase examples, not proof that this SFX library alone produced them. Their music, footage, artwork and brand assets are NOT covered by this repository's CC0 toolkit license. No affiliation or endorsement is implied. See [media notice](showcase/NOTICE.md). File hashes are recorded in [manifest.json](showcase/manifest.json).

## Quick start

**[Download the clean skill package](https://github.com/katsudc/motion-sfx/releases/latest)** — includes audio, catalogs, instructions and Python tools; excludes showcase videos.

Extract the archive. For a project-local Claude Code skill, place its contents at:

```text
your-project/.claude/skills/motion-sfx/SKILL.md
your-project/.claude/skills/motion-sfx/audio/
```

Then ask: **“Use the motion-sfx skill to sound-design my edit. Keep the music intact and show me a sound-on preview first.”**

For other agents, explicitly point them to SKILL.md. Python tools require Python 3.10+ with no third-party dependencies. A renderer or audio mixer is not included.

## Installation

Clone this repository into your project, or copy it to `.claude/skills/motion-sfx/`. Keep SKILL.md, audio, catalogs, scripts, examples and source/license records together. Showcase media is optional and not needed for skill operation.

Ask your agent:
> Read motion-sfx/SKILL.md. Choose a small palette for my edit and music. Use the actual WAV files, keep vocals clear and whooshes restrained, and deliver a sound-on preview before final export.

## Commands (Python 3.10+, standard library only)
```sh
python scripts/sfx.py search click --picks --max-ms 500
python scripts/sfx.py search --category 11 --limit 5
python scripts/sfx.py plan examples/cues.json --out my-plan.json
python scripts/sfx.py verify
python scripts/test_sfx.py
```
The planner writes timings only. It is NOT a mixer. Keep selected clips or an externally mixed stem in your project's public folder for Remotion. Do not put this entire library in a production bundle.

### Level policy
The source preparation uses category-specific strongest-100-ms K-weighted RMS targets, not integrated LUFS normalization. Estimated 4× oversampled peaks are capped at -3.15 dB. Already applied gain is recorded; do not apply it twice. Automatic sync points need visual/auditory review. Lossy OGG/MP3 sources remain lossy in information content despite WAV conversion.

### Provenance and licensing
See **CREDITS.md**, **sources/index.json**, source license notes and **LICENSE**. 374 source cuts plus 40 custom processing/synthesis variants. Original source archives are not bundled. Sources marked CC0 by their publishers are recorded individually; no warranty of underlying ownership is provided. No brand endorsement implied.

### Version 1.1
- Dependency-free catalog search and cue timing planner.
- Rate-aware sync / end alignment with negative-start trimming.
- Integrity validation and regression tests.
- English documentation, explicit source credits and public release checklist.
- Audio unchanged from v1.0; metadata is not a substitute for listening.

## Release checks
The demo, HTML browser and temporary QA output are intentionally excluded.

Run the commands above. Preserve SHA256.txt when distributing. Do not commit account data, local machine paths, private reference videos, user music or API credentials. If you change any shipped file, regenerate its checksums before release.


## Feedback and contributions

- [Report a bug or request a sound](https://github.com/katsudc/motion-sfx/issues/new/choose)
- [Discuss workflows and share results](https://github.com/katsudc/motion-sfx/discussions)
- [Contribution guide](CONTRIBUTING.md)

If this toolkit helps your project, a star makes it easier for others to find. Feedback with sound IDs and concrete timing examples is especially welcome.
