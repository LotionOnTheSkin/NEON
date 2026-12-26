<!-- SPDX-License-Identifier: GPL-3.0-only -->
# NEON v0.2 user manual

NEON turns the M-VAVE FM-1 into a four-track synthwave groovebox. Pick a mood, press PLAY, and one chord progression drives every melodic track.

It is free, open-source firmware by Neon Summers, built on Leo Kuroshita’s [Felucca](https://github.com/hugelton/Felucca). This unofficial manual was written from the [v0.2 source code](https://github.com/LotionOnTheSkin/NEON/tree/v0.2) and Felucca’s documentation, not from testing on an FM-1.

## What you get

- Four tracks, each with its own sound, sharing 8 voices in total
- Five engines (JUNO, THUNDER, STRINGS, NEON, DRUM) and 220 factory sounds
- A sequencer with up to 64 steps per track
- HARMONY, WRITE and VARY, which write parts for you and keep them in key
- 32 slots for your own sounds and 4 for projects (A to D)

## Make your first loop

These steps start from a new song. Expect about 2 minutes.

1. Tap **SCL** until the screen title reads PROG.
2. Turn **KNOB 1** (MOOD) to another mood. Every empty track gets a starter part: bass, pad, arp and drums.
3. Press **PLAY**. Turn KNOB 1 again to hear other progressions.
4. Turn **ALGORITHM** to choose a track, tap **HOME**, then turn **PRESETS** to change its sound.
5. Hold **SEQ** and press the **F5** key to write a new part. Press F5 again for the next style.
6. Still holding SEQ, press **G5** to stretch that bar into a 4-bar phrase.

Don’t like a change? Hold **SAVE** to undo the last one.

If the tracks already hold steps, start clean: hold HOME, turn ALGORITHM to SYSTEM, turn PRESETS to CLEAR ALL, then press OCT+ twice. This erases the unsaved song and cannot be undone.

## Install NEON

You need an FM-1, a USB data cable, and Chrome or Edge on a computer. To look around first, load `neon.fwsc` in the [browser emulator](https://joakimeriksson.github.io/fm1-emu) and press Start.

1. Back up your projects and presets. Installing is at your own risk.
2. Download `neon.fwsc` from the [NEON releases page](https://github.com/LotionOnTheSkin/NEON/releases).
3. Connect the FM-1 by USB and close other apps that use MIDI.
4. Open the [FM-1 Firmware Hub](https://thefirmwarehub.com/), press **Connect FM-1**, pick NEON, then press **Install**. The Hub says this takes about a minute.
5. Leave the cable connected until the FM-1 restarts and shows the sunset screen.
6. Check the version: hold HOME, turn ALGORITHM to SYSTEM, turn PRESETS to INFO, then press OCT+.

If NEON is not in the Hub’s list, use any FM-1 installer that accepts a `.fwsc` file. The source also includes a command-line installer, `tools/fm1_install.py`.

In the v0.2 source, the start-up screen still says “NEON 0.1”. Go by INFO, not that line.

### Go back to the official firmware

Use M-VAVE’s own updater, or **Back to official V15** on the Firmware Hub. Felucca’s documentation warns that returning to stock can erase saved projects, so back up first.

### Moving between Felucca and NEON

- Projects made on Felucca still play on NEON, even though its engines are not in NEON’s sound list.
- Projects and user presets that use NEON’s engines do not load on Felucca.

## Controls

Every page button works two ways: tap it for its page, tap again for the next one. Six of them also open a layer of shortcuts while held.

![FM-1 panel: knobs, buttons and key names used in this manual](manual-panel.png)


Key names assume the default octave. Black keys are numbered from the left.

### Knobs, transport and octave

| Control | What it does |
| --- | --- |
| MASTER | Volume |
| SELECT | Tempo, 40 to 240 BPM |
| ALGORITHM | Selects track 1 to 4, on every page |
| PRESETS | Changes the track’s sound on most pages; on lists, moves the selection |
| KNOB 1–4 | The four cards on screen, left to right |
| PLAY | Starts and stops all tracks |
| REC | Arms the selected track; if stopped, also starts playback (except on the melodic STEP page) |
| OCT− / OCT+ | Shift the keys an octave; press both to reset. In menus and dialogs: back / confirm |

### Pages

| Button | Pages, in tap order | Hold for |
| --- | --- | --- |
| HOME | HOME, MIXER, CLOCK, DRIVE | Menu |
| FX | FX, SLICER, INSERT, INSERT 2, DLY, REVERB, CHORUS | Performance effects |
| SCL | SCL, CHORD, PROG | Root key and scale |
| ENV | ENV, ENV DEST | None |
| LFO | LFO, LFO 2, LFO DEST, MOD | Temporary knob moves |
| EDIT | EDIT 1, EDIT 2, (LANES, LANES 2 on drums), VOICE, VOICE 2, VOICE 3 | Engine picker |
| GLO | SONG | Mutes, solos, tap tempo |
| SAVE | USER, PRESETS, PHRASES, PROJECT, TOOLS | Undo |
| ARP | ARP, ARP 2 | None |
| SEQ | STEP, DETAIL, AUTOMATION | Sequence tools |
| REC | None (arms the track) | Clear and click settings |

Most buttons reopen the page you last used in that group. SAVE always opens USER first.

### Hold-layer key map

Hold the button, then press a key. Double-tap FX, SCL, EDIT, GLO, SEQ or REC to lock its layer open; tap it again to close.

| Key | FX | SEQ | GLO | EDIT | REC |
| --- | --- | --- | --- | --- | --- |
| F3 | Repeat 1/8 | Clear | Solo T1 | JUNO | Clear sequence |
| G3 | Repeat 1/16 | Reverse | Solo T2 | THUNDER | Click on/off |
| A3 | Repeat 1/32 | Shift left | Solo T3 | STRINGS | Count-in |
| B3 | Reverse | Shift right | Solo T4 | NEON | Click level |
| C4 | Low-pass | Random | Unmute all | Init sound |  |
| D4 | High-pass | Cook | MIDI Learn | Clean init |  |
| E4 | Tape stop | Beat (drums) | Fill (hold) |  |  |
| F4 | Freeze | Euclid | Tap tempo |  |  |
| G4 | Octave up | Clear lane (drums) |  |  |  |
| A4 | Octave down | Reverse lane (drums) |  |  |  |
| B4 | Flanger | Fill lane (drums) |  |  |  |
| C5 | Phaser | Random lane (drums) |  |  |  |
| D5 | Reverb throw | Double length |  |  |  |
| E5 | Echo throw | Halve length |  |  |  |
| F5 |  | **WRITE** |  |  |  |
| G5 |  | **VARY** |  |  |  |
| Black 1–4 | Mute T1–T4 while held | Drum lane | Mute T1–T4 | Drum lane mute |  |
| Black 5–8 |  | Drum lane |  | Drum lane mute |  |
| KNOB 1–4 | Filter, crush, throw, depth | Length, division, swing, gate | T1–T4 levels | Engine, sound, favorite | Click, count-in, level |

- **DRUM** has no key in the EDIT layer. Hold EDIT and turn KNOB 1 to reach it.
- **SCL layer:** any key sets the root. KNOB 1–4 set root, scale, chord and voicing.
- **OCT−** puts back what you changed since a layer opened. With FX it works only when FX LATCH is on, and turns every effect off.
- **GLO + PLAY** restarts from the top. **GLO + SELECT** always sets the tempo.

## Choose and shape sounds

On HOME, turn PRESETS to step through the sounds. Loading a sound never changes your steps.

To browse by type, tap SAVE until the title reads PRESETS:

- **KNOB 1** steps through sounds.
- **KNOB 2** jumps between engines.
- **KNOB 3** marks a favorite.
- **KNOB 4** filters the list: ALL, FAV, BASS, LEAD, PAD, ARP, KEY or DRUMS.

### Factory sounds by section

| Engine | BASS | LEAD | PAD | ARP | KEY | DRUMS | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUNO | 13 | 11 | 13 | 16 | 14 |  | 67 |
| THUNDER | 28 | 20 | 18 | 23 | 24 |  | 113 |
| STRINGS |  |  | 7 |  | 1 |  | 8 |
| NEON | 5 | 4 | 8 | 3 | 2 |  | 22 |
| DRUM |  |  |  |  |  | 10 | 10 |
| **All** | **46** | **35** | **46** | **42** | **41** | **10** | **220** |

The drum kits are DRUM KIT, GATED 85, 808 NIGHT, DRIVE KIT, NEON KIT, PERC 84, LINN 82, DMX 83, BIG GATE and HEX PADS.

Some sounds, most often in the ARP section, switch on the track’s arpeggiator. It switches off again when you load another factory sound.

### Engine controls

The HOME knobs are the quickest way to shape a sound. The full set is under EDIT.

| Engine | HOME knobs 1–4 | EDIT 1 | EDIT 2 |
| --- | --- | --- | --- |
| JUNO | Cutoff, resonance, pulse, release | PULS, MODE, SAW, SUB | CUT, RES, HPF, NOIS |
| THUNDER | Cutoff, detune, mix, release | WAVE, INT, DET, MIX | CUT, RES, DRV, SLOP |
| STRINGS | Cutoff, ensemble, balance, release | REG, ENS, SPD, BAL | CUT, HPF, AIR, KTR |
| NEON | Cutoff, spread, move, release | WAVE, SPRD, SIDE, MOVE | CUT, RES, WARM, KTR |
| DRUM | Tune, tone, decay, snap | KIT, TUNE, TONE, DECY | SNAP, ACC, KICK, DRV |

- **JUNO:** MODE sets how the pulse width moves: MAN (fixed), an LFO rate, or ENV (the envelope).
- **THUNDER:** INT is the interval between the two oscillators in semitones. SLOP picks a 12 or 24 dB filter.
- **STRINGS:** REG picks the octaves, from 16' to 4'. AIR adds breathy noise.
- **NEON:** WAVE picks SUPER, PWM, SUB or JUNO. Some of the other knobs change name to suit.
- **DRUM:** LANES and LANES 2 set the level of each of the eight drums.

### Voice, envelope and modulation

- **EDIT > VOICE** sets POLY, MONO, LEG (legato) or UNI (unison), plus glide.
- **EDIT > VOICE 2** sets unison detune and pan. **VOICE 3** sets stereo spread and aftertouch, which only keys F3 to C5 sense.
- **ENV** sets attack, decay, sustain and release. On ENV DEST, ESYNC switches the times to note values.
- **LFO 2** syncs the LFO to the tempo.
- **LFO > MOD** has four slots. KNOB 1 picks the slot, then set source, destination and amount.
- **Temporary moves:** hold LFO and turn a knob. The value snaps back when you let go. Press OCT+ first to keep it.

### Save your own sound

1. Stop playback, then tap **SAVE**. The USER page opens.
2. Pick one of the 32 slots with KNOB 1.
3. Press **OCT+**. If the slot is in use, press OCT+ again to overwrite it.
4. Name it: type with the keys, or turn KNOB 2 to change a letter. KNOB 3 sets the section.
5. Press **OCT+** to save, or OCT− to cancel.

## Write with HARMONY

HARMONY moves every melodic track through one chord progression. You write a part once and it follows the chords.

### Set the progression

Tap SCL until the title reads PROG.

| Knob | Card | What it does |
| --- | --- | --- |
| 1 | MOOD | Loads a progression and sets all melodic tracks to follow it |
| 2 | SLOT | Picks which chord to edit, up to 8 |
| 3 | CHORD | Changes that chord; “-” ends the progression there |
| 4 | BARS | Length of each chord: 1, 2 or 4 bars |

To add a chord, turn SLOT one past the last chord, then turn CHORD. While stopped, the keys play over the chord in SLOT, so you can try it out.

| Mood | Progression in minor |
| --- | --- |
| DRIVE | i – VI – III – VII |
| DAWN | III – VII – i – VI |
| NIGHT | i – iv – VI – v |
| MYST | i – VII – VI – VII |
| HEART | i – iv – VII – III |
| RISE | VI – VII – i – i |
| OWN | Your own; set as soon as you edit a chord |

Moods add starter parts only to empty tracks, and only while stopped.

### Set the key

- Root and scale belong to each track. For a new key, set the same root on every melodic track.
- Hold SCL and press a key to set the root of the selected track.
- On a following track, always write in C. The C key plays the root of whatever key you chose.
- To stop a track following, change QNT on the SCL page from PROG to another setting.

### WRITE: draft a part

Hold SEQ and press F5. NEON reads the section of the track’s sound and writes one bar. Each press moves to the next style.

| Sound section | Styles, in order |
| --- | --- |
| BASS | Octaves, Gallop, Offbeat, Roots |
| PAD | Hold, Pulse, Stabs, Sevenths |
| ARP and KEY | Up, Up-Down, Broken, Strange |
| LEAD | Hook, Answer, Soar, Riff |
| DRUMS | Motorik, Outrun, Halftime, Gated |

⚠️ WRITE replaces all the track’s steps without asking. Hold SAVE to get them back.

### VARY: turn one bar into four

Hold SEQ and press G5. The track must be 16 steps or shorter. Bar 2 answers bar 1, bar 3 repeats it, and bar 4 resolves to the root. A drum track gets a tom fill instead.

### Chord keys

On SCL > CHORD, set CHRD to play a chord with one finger. DIA3 and DIA7 build chords from the scale. The others are fixed shapes, such as MIN7 or SUS4. VOIC changes the voicing.

## Sequence

Each track loops its own pattern of 1 to 64 steps. Tap SEQ for the STEP page.

### Record live

1. Tap **REC**. If stopped, playback starts.
2. Play the keys. Notes land on the nearest step.
3. Tap REC again to stop recording.

To get a count-in, hold REC and press A3. To get a click, hold REC and press G3.

### Enter melodic notes one step at a time

1. Stop playback, open SEQ > STEP and tap **REC**.
2. Play a note, or hold up to four together. The cursor moves on when you let go.
3. Use the knobs to fix a step: KNOB 1 step, KNOB 2 note, KNOB 3 length, KNOB 4 accent or slide.

Tap EDIT to clear the current step. With patterns longer than 16 steps, PRESETS jumps a page of 16 at a time.

### Program drums on the grid

On a drum track, STEP shows a grid.

- **White keys** are the 16 steps on screen. Press one to add or remove a hit.
- **Black keys 1–8** pick the drum.
- **Black key 9**, held, turns white-key presses into accents.
- **Black keys 10 and 11** change page on patterns over 16 steps.

### Pattern length and tools

Hold SEQ and turn KNOB 1 for length, KNOB 2 for step size, KNOB 3 for swing and KNOB 4 for note length. The keys run the tools in the key map above.

- **Cook** changes the pattern slightly on each press.
- **Euclid** spreads hits evenly. Set HITS, STEPS and ROT with KNOB 1–3, then press OCT+ to keep or OCT− to cancel.

### Step detail

SEQ > DETAIL edits the step under the cursor. Turn PRESETS to move between steps.

| Knob | Card | What it does |
| --- | --- | --- |
| 1 | CHANCE | 0 to 100%, then conditions: 1:2 plays every second loop; FILL plays only while GLO + E4 is held |
| 2 | RATCH | Repeats the step 1 to 4 times |
| 3 | NUDGE | Moves it early or late; needs QUANTIZE OFF on SEQ > AUTOMATION |
| 4 | VEL | Velocity, 1 to 127 |

### Automation and per-step settings

- **Record knob moves:** arm the track with REC, play, and turn a knob.
- **Lock a value to one step:** first open the sound page you want. Then go to SEQ > STEP, hold a step and turn a knob. On melodic tracks, arm REC while stopped and hold that step’s note key.
- **Edit or remove them:** SEQ > AUTOMATION lists everything. EDIT deletes the selected row.

All four tracks share 128 automation records.

### Arpeggiator

Tap ARP. KNOB 1 picks the mode, KNOB 2 the speed, KNOB 3 the octaves and KNOB 4 the note length. ARP 2 adds swing, probability, hold and note order.

### Phrases

SAVE > PHRASES has 20 ready-made one-bar patterns. Pick one with KNOB 1 and press OCT+. DRIVE BS, PULSE 8, PAD BAR, STABS, ARP 16, LEAD 80 and DRIVE BT were made for NEON.

## Mix and effects

Tap HOME from HOME to reach the MIXER. ALGORITHM picks the track; KNOB 1–4 set level, pan, reverb send and mute.

| Page | What it does | Applies to |
| --- | --- | --- |
| FX | Distortion amount, plus sends to chorus, delay and reverb | Track |
| SLICER | GATE, STUT (stutter) or PUMP | Track |
| INSERT, INSERT 2 | Drives, bit crush, phaser, flanger or chorus, then its wet/dry mix | Track |
| DLY | Delay time, feedback, color and mix | All tracks |
| REVERB | ROOM, SPRING or HALL, with size and damping | All tracks |
| CHORUS | Speed and depth of the stereo chorus | All tracks |

### PUMP: the sidechain sound

1. Select the track and tap FX until SLICER appears.
2. Turn KNOB 1 to **PUMP**. The track ducks on every beat.
3. Turn KNOB 4 (DEPTH) for how far it ducks.
4. Turn KNOB 2 (PAT) for how slowly it swells back. RATE has no effect here.

### Performance effects

Hold FX and hold a white key; the effect lasts until you let go. To put a different effect on a key, hold FX and that key, then turn PRESETS.

If holding both is awkward, turn on MENU > CONTROL > FX LATCH. Each press then switches the effect on or off.

### DRIVE screen

Tap HOME three times from HOME. The grid rolls with the tempo and the sun swells with the music. Tap HOME again to leave.

## Save and arrange a song

A project holds all four tracks: sounds, steps, mix and progression. There are four slots, A to D.

### Save or load a project

1. Stop playback, then tap SAVE until the title reads PROJECT.
2. Pick a slot with KNOB 1.
3. Turn KNOB 4 right to pick SAVE, or KNOB 3 to pick LOAD.
4. Press **OCT+**. When saving, press OCT+ again to accept the name. A slot in use asks before it is overwritten.

### Chain projects into a song

1. Save each part of the song to its own slot, for example verse in A and chorus in B.
2. Tap **GLO** to open SONG.
3. Turn KNOB 1 to **+ ADD**, then turn KNOB 4 to add a section and set how often it repeats (1 to 16).
4. Turn KNOB 2 to choose a track, then KNOB 3 to choose its slot. “-” rests that track for the section.
5. Repeat for up to 16 sections, then press **PLAY** on this page. The song stops after the last section.
6. Stop, then save again into the slot you have loaded. The arrangement is stored with that project.

⚠️ A song borrows only the steps, automation and progressions from the slots. The **sounds are the ones loaded now**, so use the same sounds in every slot.

The FM-1 also autosaves your current work after about 10 seconds stopped and untouched, and restores it at power-on. This is separate from the four slots.

## MIDI and USB

The FM-1 works as a USB MIDI device and as a stereo USB audio input for recording. It also accepts MIDI on its TRS input.

- **Channels:** MIDI channels 1–4 play tracks 1–4 by default. Change this at MENU > MIDI > MIDI IN.
- **Follow an external clock:** on HOME > CLOCK, set CLK to USB or TRS.
- **MIDI Learn:** hold GLO and press D4. Turn the knob you want to control, then move a control on your controller. Press OCT+ when done. It holds up to 16 assignments.
- **Program Change** picks a sound from the track’s current engine. On DRUM it picks the kit.

| CC | Controls |
| --- | --- |
| 5 | Glide |
| 7 | Level |
| 10 | Pan |
| 72 / 73 / 75 | Release / attack / decay |
| 91 / 93 / 94 | Reverb / chorus / delay send |

The usual filter controls, CC 74 (brightness) and CC 71 (resonance), are not mapped for JUNO, THUNDER, STRINGS or NEON in v0.2. Use MIDI Learn to control cutoff and resonance.

## Settings worth knowing

Hold **HOME** for the menu. ALGORITHM changes tab, PRESETS moves between rows, KNOB 1 changes a value, and HOME closes it.

| Setting | Where | Why change it |
| --- | --- | --- |
| COLOR | DISPLAY | SUNSET is NEON’s default; 10 others are built in |
| LARGE | DISPLAY | Bigger labels and values on the knob cards |
| HOME | DISPLAY | Show all four tracks, or their levels, instead of the scope |
| SCREEN OFF | DISPLAY | Darken the screen after 5 to 60 minutes; off by default |
| BPM LOCK | CONTROL | Stops SELECT from changing the tempo by accident |
| FX LATCH | CONTROL | Makes the FX keys switch on and off instead of hold |
| CHORD ENTRY | CONTROL | ADD builds a chord on a step one key at a time |
| SPEAKER EQ | AUDIO | Suits the small speaker; also affects headphones and USB, so use FLAT to record |
| USB LEVEL | AUDIO | FIXED keeps the recording level steady when you turn MASTER |
| TUNE | AUDIO | Tunes the project by up to 50 cents either way |
| RESTORE LAST | SYSTEM | Turns the autosave on or off |
| HELP | SYSTEM | Shows a short hint as each page opens; useful while learning |
| CLEAR ALL | SYSTEM | Starts a new song; saved projects stay |

## Troubleshooting

| Problem | Try this |
| --- | --- |
| Notes cut off when all tracks play | The four tracks share 8 voices. Use fewer pad notes or shorter releases. |
| The keys play the “wrong” notes | The track follows the progression. On SCL, change QNT from PROG to OFF. |
| WRITE wiped a part | Hold SAVE before making another change. Undo goes back one action only. |
| STOP TO SAVE or STOP TO EDIT appears | Press PLAY to stop, then try again. |
| Song plays with the wrong sounds | Songs use the sounds loaded now. Load the project with the right sounds first. |
| NO CLOCK appears | CLK is set to USB or TRS and no clock is arriving. Set CLK to INT on HOME > CLOCK. |
| Nudged steps still play on the grid | On SEQ > AUTOMATION, set QUANTIZE to OFF. |
| An UPDATE MODE countdown appears | You are holding OCT− and OCT+ together. Let go before 5 seconds to cancel. |
| A button or knob does the wrong thing | Run MENU > SYSTEM > CALIBRATION. |
| Washed-out colors or a blank screen on a newer FM-1 | See the note below. |
| Install stops or the FM-1 stays black | Try another USB data cable and close other MIDI apps, then install again. If that fails, hold OCT− while switching on, as the Firmware Hub advises, and install again. |

**Newer FM-1 units:** Felucca fixed washed-out colors and blank screens on some newer units in version 1.8.4. NEON v0.2 does not include that screen fix, so it may be affected.

Report NEON problems on the [NEON repository](https://github.com/LotionOnTheSkin/NEON), not to M-VAVE or Felucca.

## Sources

- [NEON v0.2 source and README](https://github.com/LotionOnTheSkin/NEON/tree/v0.2)
- [NEON releases](https://github.com/LotionOnTheSkin/NEON/releases)
- [Felucca manual](https://github.com/hugelton/Felucca/wiki) and its [release notes](https://github.com/hugelton/Felucca/wiki/Release-Notes)
- [FM-1 Firmware Hub](https://thefirmwarehub.com/)
