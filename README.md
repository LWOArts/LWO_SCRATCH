# LWO_SCRATCH

LWO_SCRATCH is a Windows VST3 DJ scratching instrument in development. FL Studio is the first validation host. The first milestone is a playable prototype to evaluate hand response before VST3 packaging.

## Build milestones

### 1. Playable single-deck prototype

- Load a sample and display its waveform with a cue marker.
- Scratch a virtual record with a mouse or touchscreen. Playback speed and pitch are linked as on vinyl, and reverse motion plays the sample backward.
- Adjust normal playback speed and vinyl-linked pitch.
- Play the crossfader with adjustable cut sharpness and keyboard control.
- Choose whether releasing the record resumes playback or stops it.

### 2. Pattern engine and editor

- Live mode supports manual record and fader performance. Pattern mode plays MIDI-triggered scratches in sync with the DAW tempo.
- Combined mode gives manual record movement priority while the record is held and returns control to the pattern on release.
- Record hand movements and fader cuts into editable patterns with separate record-motion and fader-cut lanes.
- Include baby scratch, chirp, transformer, and flare starter patterns.
- Store record motion and fader timing independently of the loaded sample so patterns can be reused.

### 3. Windows VST3 and FL Studio validation

- Integrate MIDI pattern triggering and crossfader mapping, host tempo, automation, and plug-in state persistence.
- Verify responsive playback through zero speed and reversal, rhythmic fader cuts at different sharpness settings, pattern timing across tempos, and predictable live-to-pattern handoffs.
- Verify safe sample loading and reliable project save and restore.
- Test touchscreen input in the Windows host. Validate multi-touch on the target host and device.

## Open implementation decisions

- Prototype and native plug-in frameworks.
- Sample-relative units for record motion.
- Whether Combined mode resumes at the ongoing timeline position or restarts the pattern on release.

## Deferred scope

Two decks, effects, independent pitch and time processing, and validation in additional DAWs or platforms.

## Status

Two browser prototypes are available for comparison. Open either one in Chrome or Edge; nothing needs installing.

- [`LWO_SCRATCH.html`](LWO_SCRATCH.html): single-deck prototype (milestone 1).
- [`claude-prototype/prototype.html`](claude-prototype/prototype.html): single-deck prototype plus the pattern engine (milestones 1 and most of 2). Its notes, with proposed answers to the open decisions above, are in [`claude-prototype/NOTES.md`](claude-prototype/NOTES.md).

The compiled VST3 is pending.
