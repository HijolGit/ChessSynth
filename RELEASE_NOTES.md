# ChessSynth: release notes

## v2.3 · 30 November 2026

### Changed: intensity is calculated from scratch
Only the way the intensity number is computed changed. What the number controls (tempo, sound mix, waveforms) is untouched. The score blends six objective factors, each with its own weight so they can be fine-tuned later (constants `IW` and `IK` in the source):
- **Opening style**: the opening's aggressive / positional grade.
- **Volatility**: checks, captures and promotions per 10 moves, the busiest 20-ply window, and material swings.
- **Sacrifices**: material of 2 points or more given up and not recovered within 4 plies.
- **Material imbalance**: the gap in material and mismatched piece types after move 10.
- **King safety and exposure**: pawn shield, attacks on the king zone, king stuck in the centre late in the game, advanced king.
- **Bonuses**: opposite-side castling and checkmate.
- **Scale**: a final gain (`IG` in the source) is calibrated so that the Immortal Game (Anderssen vs Kieseritzky, 1851) lands at 95 %. The Opera Game is about 94 %, a typical modern grandmaster game 20 to 40 %.

### New
- **Low-pass** (cut-off only) in the effects section, next to reverb and delay.
- **Real-time controls**: drums (on/off, probability) and all effects (delay, reverb, low-pass, drone) can be changed while playing, with no stop / play.
- **Full screen** button for the chessboard.
- **Capture octave notes are now bells.** The two notes played one octave up on every capture (start square, then arrival square) use a bell voice (sine with two inharmonic partials, fast attack, about 2.6 s ring) instead of the piece's pluck, so they no longer blend into the piece's own sound.
- Subtitle: "Turn any chess game into a unique soundscape !".
- "Paste your PGN" hint under the paste box.

### Changed
- Title is now **ChessSynth**; title and subtitles are centred.
- **English is the default language.**
- **New defaults**: Lo-fi drums on at 90 % probability, reverb and delay at 40 %, drone in saw at 90 % volume with an 800 Hz cut-off.
- **New interface** for panels, faders and toggles (the chessboard itself is unchanged).
- The drone cut-off slider is finer and can be nudged with the arrow keys.

### Fixed
- **Thin black lines on the board**: the checkerboard is now drawn as crisp squares and the board size is snapped to the screen's pixel grid. Measured at several pixel ratios (1, 1.25, 1.5, 2.625, 3), no stray pixels remain. The board also no longer overflows narrow phone screens.
- **No sound on Android**: audio is now created and unlocked inside the Play tap, uses a playback-oriented latency, resumes itself if the browser suspends it, and scheduling no longer depends on screen redraws. If the browser still blocks it, a message asks to tap Play again. Not tested on a real Android device.

### Notes
- One game still gives one piece of music: there is no randomness anywhere.

## v2.2 · 30 November 2026

### New
- **The tonic now follows the nature of the opening**, from C (the most passive openings) to B (the most aggressive), one semitone per grade, 12 grades in all. Examples: London System, Colle and Berlin sit on C; Caro-Kann and Slav on C sharp; Ruy Lopez and the Queen's Gambit on E; the Sicilian on G sharp; the Najdorf on A; the Dragon, Smith-Morra and Benko gambits on A sharp; the Danish, Latvian and Englund gambits on B. The whole register climbs with the aggression of the opening, and the drone, the basses and the tonic tom follow it.
- The info line under the board now also shows the tonic.
- The full grade table is in the rulebook comment at the top of the source.

### Changed
- The tonic used to be fixed on C for every game.

## v2.1.1 · 30 November 2026

### Changed
- **Capture shimmer** is quieter (about 4 dB lower) and is back in its original register, centred on the capture file. In v2.1 it had been moved one octave higher.

### New
- **Capture two notes, one octave up.** Every capture now also replays the capturing piece's start square then arrival square as two short plucks one octave higher, in that piece's own waveform. They are in addition to the piece's normal sound.

## v2.1 · 30 November 2026

### New
- **Loop** (ping-pong) is back on the page. The game plays through, then plays backwards move by move (start and arrival squares swapped, the board rewinds), then forwards again, and so on.
- **Checkmate finale.** The scale falls from two octaves up to the tonic, slowing down (about 3 s), and lands on a long tonic (7 s, doubled an octave below).
- **Queen lost.** When a queen is captured, three bass tonic hits are played in a tresillo (slots 1, 4 and 7 of eight eighth-notes), in the same two octaves as the promotion hit.
- **Double harmonic major** scale, used for Alekhine's Defence (it was harmonic minor before).
- **Web package** (`chesssynthengine-web.zip`): a single static `index.html`, ready to host anywhere.

### Changed
- **Intensity is much more decisive.** Most of the change now happens between 30 % and 70 %.
  - Sound mix (pad / slide / pluck / two notes): 20 % = 80 / 16 / 3 / 1, 50 % = 22 / 46 / 14 / 18, 80 % = 4 / 14 / 32 / 50. Every sound is still always present at least once.
  - Waveforms follow the same curve, from sine to triangle, square and saw. The opening's variation can only push a piece half a step away from it.
  - Tempo is linear: 133.33 x intensity - 10 BPM, kept between 20 and 130 (30 % = 30 BPM, 90 % = 110 BPM). It used to range from 22 to 58 BPM.
- **Capture arpeggio** (root and fifth over two octaves) now starts one octave higher.
- **Drone** defaults are triangle, 3 kHz cut-off, 70 % volume. The volume scale was recalibrated so 70 % is about as loud as the old default. The drone now fades out shortly before the end of the game (about two beats before, over four seconds) and is silent about three seconds after it. It does not fade when looping.
- **Subtitle** is now "Ever wonder what your chess sounds like ?".
- **Rules** are no longer shown on the page. They live in an HTML comment at the top of the source, with the full list of MIDI channels.
- Playback and WAV rendering now leave room for the long final tonic.

### MIDI
- New channel 13 for the checkmate finale. Channels (counted from 1): 1 pawn, 2 knight, 3 white bishop, 4 black bishop, 5 rook, 6 white queen, 7 black queen, 8 king, 9 captures, 10 not used (General MIDI drums), 11 castling, 12 promotion and lost-queen bass hits, 13 mate.
- Long notes (the final tonic) are exported with their real length.

### Notes
- One game still gives one possible piece of music: there is no randomness anywhere.
