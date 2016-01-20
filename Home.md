# Anja Wiki

## Properties of a slot
There are 128 slots. They are mapped to keyboard scancode and MIDI note number through look-up tables. A slot contains

* Filename
* Description
* A key color to show on the screen keyboard
* A key label derived from the description
* Playback start
* Playback stop
* Playback gain in dB
* Playback gain randomness (Uniform distributed value added to playback gain in dB)
* Sample rate (TODO: Varying playback speed/sample rate has low prio. Currently, every clip is rendered using the same sample rate as the audio engine)
* Playback channel
* Flags:
 - LOOP 0x1
 - SUSTAIN 0x2
 - READONLY 0x4
 - GAIN_ONLOOP_SET 0x8

If both LOOP and SUSTAIN, stop on next keystroke or by fade out command.

## Channel properties
**This is not yet implemented**
There are 16 channels corresponding to the MIDI channels. A channel has

 * Regular playback gain
 * Fade-out time (TODO)

When output level has become less than a certain value during fade-out, all tracks on that channel is stopped and playback gain is restored.

## Session properties
 * Maps between Slots and MIDI keys and keyboard scancodes.
 * All waveform data (Loaded from slots)
 * Current keyboard layout (Loaded from slots)
 * Session filename (Not stored in session file)
 * Session directory (Not stored in session file)
 * Session title (This is used to identify Anja in the JACK patchbay)
 * Master output level (TODO)
 * States:
  - current slot
  - ONLINE (This is managed by a pointer to an AudioConnection object)
  - RECORD_MODE (TODO: low priority)

## Tests
 * The program must run 6h without loosing sync
 * The program must not leak data during operation
