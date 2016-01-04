# Anja Wiki

## Properties of a slot
There are 128 slots. They are mapped to keyboard scancode and MIDI note number through look-up tables. A slot contains

* Filename
* Description
* A key color to show on the screen keyboard
* A key label derived from the description
* Playback start
* Playback stop
* Playback gain (Implemented but not wired to GUI)
* Playback gain standard deviation (TODO: What random distribution should be used to vary gain)
* Sample rate (TODO: Varying playback speed/sample rate has low prio. Currently, every clip is rendered using the same sample rate as the audio engine)
* Playback bus (TODO)
* Flags:
 - LOOP 0x1 (TODO)
 - SUSTAIN 0x2 (TODO)
 - READONLY 0x4 (TODO)

If both LOOP and SUSTAIN, stop on next keystroke or by fade out command.

## Bus properties
**This is not yet implemented**
There are 16 buses corresponding to the MIDI channels. A bus has

 * Regular playback gain
 * Fade-out time

When output level has become less than a certain value during fade-out, all tracks on that bus is stopped and playback gain is restored.

## Session properties:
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