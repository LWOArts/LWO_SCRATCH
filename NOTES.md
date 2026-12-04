# LWO_SCRATCH: prototype notes

## What's here

`LWO_SCRATCH.html` is a playable single-deck prototype covering Milestone 1 plus most of Milestone 2. It runs in Chrome or Edge with nothing to install. Double-click the file; audio starts on your first click, drag or key press. A built-in "ahh" test sample loads automatically, and you can load or drop your own file (up to 64 MB and two minutes).

| Brief item | Status in prototype |
|---|---|
| Sample load, waveform, cue marker | ✅ auto-cue on first transient; click/tap the waveform to move the cue |
| Virtual record, mouse/touch | ✅ circular (grab platter) or linear-drag mapping, switchable for comparison |
| Vinyl playback (speed=pitch, reverse) | ✅ continuous through zero and reversal; Hermite interpolation |
| Pitch control | ✅ ±8/16/50 % |
| Crossfader + cut sharpness + keyboard + MIDI | ✅ hold `X` to cut; MIDI learn; hamster reverse |
| Release behaviour | ✅ resume / stop, with adjustable motor start and brake times |
| Live / Pattern / Combined modes | ✅ |
| Starter patterns | ✅ baby, chirp, transformer, flare (keys 1–4, MIDI notes 60–63) |
| Record performance → pattern | ✅ records platter motion + fader cuts relative to cue |
| Pattern editor | ⚠️ view only (two lanes + playhead); editing is the next step |
| DAW tempo sync | ⚠️ internal BPM; host sync arrives with the VST3 |

Tuning knobs for the feel tests are **hand smoothing** (latency vs. jitter), **motor start/brake**, **cut sharpness**, and **mapping**. Write down the values that feel right; they become the plug-in defaults.

## How this prototype was put together

It merges two earlier prototypes. Both were run through the same scripted hand test: drag the record forward 200 px, then back to the start.

| | First prototype (ChatGPT) | Second prototype (Claude) |
|---|---|---|
| Hand model | drag **speed** sets playback rate | record **position** follows the hand |
| Forward distance vs. expected | 10–22 % short | exact |
| Error on return to start | up to ~1,270 samples (~26 ms), varies per stroke | 0 |

With the speed-based model, every stroke leaves a small error that depends on when input events arrive. On a touchscreen those errors add up, so repeated scratches drift away from the cue. The position-based model can't drift, so the merged prototype keeps it, along with the second prototype's engine, motor model and pattern system.

From the first prototype it takes:

- audio that starts on your first action, with no start screen;
- protection when loads overlap (only the newest load applies) and when a load fails (the current sample stays loaded);
- releasing the record, the `X` cut and held pattern keys when the window loses focus;
- fading out at near-zero speed and near the sample's ends, and fading in after jumps, to avoid clicks;
- keyboard control of the cue (arrows, Shift for 100 ms steps) and the crossfader (arrows, Home/End), with screen-reader labels and visible focus.

## Answers to the brief's open decisions

1. **Prototype framework: a browser prototype now, JUCE for the real thing.** The browser version takes minutes to iterate and works with your touchscreen today. Its engine (`Deck` in the worklet) is about 100 lines of per-sample code that ports directly into a C++ `processBlock`. Don't polish it further than feel-testing needs.
2. **Plug-in framework: JUCE 8 with CMake.** Build the Standalone and VST3 targets from day one. Standalone lets you test without FL Studio in the loop. The alternatives are iPlug2 (lighter, but a smaller community) and the raw VST3 SDK (too much plumbing). JUCE's license is free for revenue under its threshold; check the current terms before you sell.
3. **Sample-relative motion units: platter rotations relative to the cue, over time in beats.** At 33⅓ rpm, 1 rotation = 1.8 s of audio. This is what makes a pattern sample-independent: the same baby scratch works on any sample because it moves the "record," not the audio. The fader lane holds open/closed events in beats.
4. **Combined mode: resume at the ongoing timeline position, not a restart.** The pattern keeps running underneath your hand, so letting go drops you back in on the beat, like a DJ releasing on the one. It's implemented that way here (with a 1.5 ms glide to avoid a click). Restart-on-release could be an option later.

## Gaps in the brief worth adding

- **VST3 doesn't deliver MIDI CC to plug-ins as MIDI.** The host converts CCs to parameter changes through `IMidiMapping`. "MIDI mapping the crossfader" therefore means exposing the fader as an automatable parameter and implementing `IMidiMapping`, or relying on FL's own Link-to-controller. Decide this before Milestone 3; it's the most common surprise.
- **Touch inside FL Studio arrives as mouse events.** Expect a single pointer, so you can't move the platter and the fader at once by touch inside the host. Keyboard plus MIDI is the reliable way to cut while scratching. Treat multi-touch as "Standalone only" unless testing proves otherwise.
- **Aliasing on fast strokes.** At 3–10× speed, naive resampling aliases harshly. The prototype uses a speed-tracking low-pass as a stand-in. The plug-in needs proper band-limited variable-rate resampling (windowed sinc, or 2× oversampling with a tracking filter).
- **Pattern trigger quantisation.** Should a MIDI note start the pattern immediately, or on the next 1/16 of host time? For DAW use, I'd suggest aligning pattern beat 0 with the note's position, so patterns stay locked to the grid even when notes are drawn slightly late.
- **Motor model parameters** (start/brake time, slipmat) belong in the scope. They're half of how a scratch "feels," and you'll want them saved with the project.
- **Sample loading off the audio thread.** Decode on a background thread, then swap the buffer atomically. Save the file path, and optionally embed the audio in the plug-in state, so FL projects reopen even if the file has moved.
- **Note numbering.** FL calls MIDI note 60 "C5"; most other DAWs call it C3 or C4. Label notes by number in the UI.

## Suggested next steps

1. Spend 30 minutes feel-testing the prototype with mouse and touchscreen, and record the tuning values.
2. Add fader-lane editing (1/16 grid toggles) and motion-lane point dragging to the prototype if editor UX is still an open question.
3. Set up the JUCE CMake project in the `LWO_SCRATCH` repo and port the `Deck` engine, adding band-limited resampling.
4. Wire host tempo (`AudioPlayHead` PPQ), MIDI note triggers, and parameters plus state, then validate in FL Studio.
