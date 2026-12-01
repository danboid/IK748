# sid2uze

Convert C64 SID music to a MIDI file and a Uzebox patch file.

    pip install py65
    python3 sid2uze.py convert tune.sid --out tune             # PSID file
    python3 sid2uze.py convert --ram dump.bin --init AE00,AE09 --play AE0C --out tune
    python3 sid2uze.py analyse ...        # activity / size report only
    python3 sid2uze.py dump ... --out regs.txt

Writes tune.mid, tune_patches.inc and tune_report.txt. Use --seconds to set the capture
length (long enough for the start of the tune to come round again; --loop START,LENGTH
in seconds forces it) and --cache FILE to keep
the captured register log, so reruns skip the slow 6502 emulation.

--max-tail SECONDS (default 2) trims silence before the loop point, so tunes that end with
a long fade or pause restart promptly. --gap N (default 4) writes a note-off only before a
rest of at least N frames.

Then convert the MIDI with the Uzebox midiconv tool:

    midiconv -f 72 -1 -2 -3 tune.mid tune_song.inc

The MIDI file uses 50 ticks per quarter note at 60 BPM (one tick per C64 frame), so -f 72
gives Uzebox 60 Hz frames and the tune plays at the original speed. -1 -2 -3 keep the
note-offs sid2uze writes on the three tonal channels: it only writes one where a voice falls
silent before its next note (--gap, default 4 frames), since back-to-back notes retrigger
the channel anyway. This keeps rests correct at a fraction of the size of full note-offs. Loop markers S/E are written when
a loop is found. Audition tune_patches.inc in UzeSynth or with uzerender.

UzeTracker song (--uzt)

    python3 sid2uze.py convert tune.sid --out tune --uzt

also writes tune.uzt: the song with its patches, ready to load in UzeTracker (Disk Op,
SONGS). Copy it to the SD card under an 8.3 name.
- Timing is frame-exact: tempo 125 makes the tracker tick 50 times a second, once per
  C64 frame, and the speed (ticks per row) is the tune's own step length, found from the
  note starts (Commando: 6). Notes off that grid get an EDx note delay.
- Voices 1-3 go to tracker channels 1-3 and drum hits to channel 4 (noise). The note-offs
  sid2uze writes become OFF cells.
- Instruments become patch slots 00-63 (drums first), named after the SID settings, e.g.
  "sq50 AD0A SR2A arp". Over 64, the least used play on the closest kept patch.
- The notes become 64-row patterns, and repeated patterns are stored once. The intro before
  the loop point gets its own short pattern(s) with a D00 break, and the song's restart
  position is the loop start, so the song loops like the original.
- Each pattern's first note on a channel carries its instrument and a Cxx volume, so a
  pattern sounds the same wherever it is used in the order list. --uzt-volume N (1-127,
  default 70) sets that volume: at the 100 the MIDI and stream outputs use, four loud SID
  voices clip the Uzebox mixer.
- Limits: 64 patterns and 128 positions. If a tune needs more, sid2uze tries 32- and 16-row
  patterns before giving up; shorten it with --seconds or --loop.

How it converts
- Notes come from the gate bit (a gate cleared and set again in one frame retriggers);
  base pitch from the SID frequency register (PAL clock).
- Per note, the per-frame semitone offsets are classified: a repeating cycle becomes a
  looping arpeggio patch (PC_LOOP_START/END with NOTE_UP/DOWN steps), a one-way run
  becomes pitch steps (slides, drum drops), anything else plays static.
- Triangle -> wave 2, sawtooth -> wave 1, pulse -> the nearest of the 25/50/75% squares,
  ring-modulated triangle -> wave 6 (approximation), mostly-noise notes -> the noise
  channel as drums (MIDI channel 10; note n = patch n, drum patches come first).
- SID attack/decay/sustain map to the patch's start volume and envelope speeds using
  the SID's timing tables; similar envelopes are merged.
- Not reproduced (reported): filters, vibrato and sub-semitone bends, pulse-width
  sweeps, hard sync, exact ring modulation. RSID tunes and tunes with play address 0
  are not supported yet.

GPL-3.0-or-later.
