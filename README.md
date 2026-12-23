# Motion SFX · 1.1

A local, searchable sound library and agent skill for UI motion, kinetic typography and commercial edits.

**414 WAV assets · 14 categories · 48 kHz / 24 bit**

This is an audio toolkit, not a video generator. It does not include real Discord/Netflix/Spotify notifications, commercial music, or premium-quality guarantees.

## Showcase / Made with AI

**[▶ Open the video player](https://katsudc.github.io/motion-sfx/)**

<table>
<tr><td width="25%" align="center"><br><br><br><strong>Instagram</strong><br><a href="https://katsudc.github.io/motion-sfx/#instagram"><img src="showcase/instagram.jpg" alt="Watch Instagram"></a></td><td width="50%" align="center"><strong>Featured — Spotify</strong><br><a href="https://katsudc.github.io/motion-sfx/#spotify"><img src="showcase/spotify.jpg" alt="Watch Spotify"></a></td><td width="25%" align="center"><br><br><br><strong>Claude Code</strong><br><a href="https://katsudc.github.io/motion-sfx/#claude-code"><img src="showcase/claude-code.jpg" alt="Watch Claude Code"></a></td></tr>
</table>

Click a thumbnail to open the sound-on player.

**Publication note:** These videos are shared exactly as supplied, with no additional revisions, re-editing, audio changes or re-encoding for this publication. This describes the published files, not a claim that their entire production histories contained no revisions.

These are creator-submitted showcase examples, not proof that this SFX library alone produced them. Their music, footage, artwork and brand assets are NOT covered by this repository's CC0 toolkit license. No affiliation or endorsement is implied. See [media notice](showcase/NOTICE.md). File hashes are recorded in [manifest.json](showcase/manifest.json).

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
