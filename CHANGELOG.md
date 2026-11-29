# Changelog

Notable changes to the music-composer skill. The skill has no version numbers, so entries are dated.

## 2026-11-29

### Changed
- `notes`, `validate` and `voice --bass-file` now stop with an error that lists the tracks when a file has more than one part and no `--track` (or `--bass-track`) is given. They used to merge every part, so chords, bass and drums were analysed as one.
- `.mid` files are read as one track per MIDI channel. A single track mixing channels is split, and channel 10 is labelled "(drums)".
- `--hits` rejects positions outside one 4/4 bar (0 ≤ h < 4). Values of 4 or more used to add stray hits. Write longer patterns as clip JSON and `validate` them.
- `C2` is rejected as ambiguous, with a prompt to write `Cadd9` or `Csus2`.

### Fixed
- `validate --role chords` no longer reports offbeat stabs (`--hits 0.5,1.5,2.5,3.5`) as mismatched pushes into the next chord. A note counts as a push only if it's still sounding at the chord change.
- Slash chords whose bass isn't in the upper chord (`Ab/Bb`, `F/G`, `Ebmaj7/F`, `G6/F`) now voice with `--no-bass`. `validate --role bass` accepts their bass note on the downbeat.
- `7alt` chords no longer crash in the 3-voice `stab` and `pluck` styles with `--no-bass`. Each voicing keeps one altered tension, so these styles give 4 notes on alt chords.
- Scales are spelled correctly in sharp keys. `scale E major` no longer prints flats on its MIDI line, and D major pentatonic is `D E F# A B`, not `D E Gb A B`.
- Key names use the spelling with fewer accidentals: C# minor, not Db minor.
- `CMA7` is accepted as a major 7th.
- `Cmaj7#5` is classed as augmented, not major.
- `analyze` no longer explains an altered V7 in a major key as "borrowed from harmonic minor". It names the altered notes instead.
