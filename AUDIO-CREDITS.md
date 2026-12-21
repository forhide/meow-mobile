# Current audio sources

## Owner-supplied music

The project owner supplied these recordings on 2026-11-14:

- Welcome to the Realm — main menu.
- Curious Questions — opening dialogue.
- Untitled — detention storeroom.
- Curious Loop — library.
- Wooden Flute Adventure — forbidden garden.

Added on 2026-11-15:

- Pastel Shop Melody — Pip's first shop (Pip's Picnic).
- Buant Teamwork — the failed wizards' area.

Added on 2026-11-17:

- "08. midboss_folio_warden" — the reading-room midboss, the Folio Warden ("an overly strict, very large book").
- "09. ordered_promenade" — the Ordered Promenade ("a pretty but overly tidy garden").

These are supplied recordings, not compositions by Codex. Original MP3 files,
upload filenames and SHA256 are preserved in tools/audio/sources/user_music/
(kept outside the working tree; `python3 tools/fetch_originals.py --history` restores it).
Game copies use constant-gain loudness matching and a 1.5-second tail/head
overlap for looping, encoded as Vorbis. No new notes, EQ or dynamic compression
were added. See tools/audio/import_user_music.py and data/music.json.

## Piano placeholders for remaining scenes

The four original Meowgnificent piano themes remain for scenes whose new music
has not arrived. They use fixed, repeating motifs and simple triad accompaniment
written for this game. No existing soundtrack or demo MIDI was copied.

## Recorded piano

- **Salamander Grand Piano v3**, recorded by **Alexander Holm**, 48kHz/24-bit, soft velocity layer4.
- Original: https://archive.org/details/SalamanderGrandPianoV3
- FLAC conversion / SFZ remap: **kinwie**, sfzinstruments: https://github.com/sfzinstruments/SalamanderGrandPiano
- Pinned revision: `3382bf9496bba2486f5ab0de55a264d1dfc38404`.
- License: **Creative Commons Attribution 3.0 Unported**, https://creativecommons.org/licenses/by/3.0/ . Full text is `docs/SALAMANDER-LICENSE.txt` and `tools/audio/Salamander-LICENSE.txt`.
- Modifications: selected soft piano recordings were decoded, retuned to the score pitches, sequenced into the project's original score, filtered gently and rendered as OGG loops. The original SFZ mapping is not bundled.
- Sample SHA256/source manifest: `tools/audio/piano_samples.json`; original score: `piano_score.json`; renderer: `render_piano_score.py`.

## Effects

The 17 short, clean effects are original deterministic synthesis, revised from the v0.40 palette with gentler pitch, attack/release and a 3kHz low-pass. No external effect recording is used. They are rendered offline by `tools/generate_sound_palette.py`.

## Earlier drafts

The earlier GeneralUser GS / FluidSynth chamber-music authoring scripts and score remain in tools/audio for provenance. They no longer generate the current runtime recordings. GeneralUser GS is by S. Christian Collins; its full license remains `GeneralUser-GS-LICENSE.txt`. No SoundFont or full piano sample library is bundled with the game. Only finished recordings and attribution are distributed.
