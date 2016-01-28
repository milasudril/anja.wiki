# Anja Wiki

## A short users guide
The main interface of Anja is the Keyboard View, which shows the keyboard typing area, and (TODO) the 12 function keys. By clicking on a typing key, a corresponding Waveform slot is shown. Then a wave file can be loaded and associated with that key. Supported file formats are those supported by `libsndfile`. A Waveform slot has a description and a color, both shown in the keyboard view on the corresponding key.

In addition to identification properties, playback gain and options can be adjusted. The playback options are
 * Loop
 * Sustain
 * (TODO) Readonly
 * Set gain on loop

The loop option lets the waveform play as long as the corresponding key is down. In sustain mode, playback is not stopped until the waveform has been completely played. If booth Loop and Sustain is enabled, playback will be stopped after the last loop (after the key has been released) has been completed.

Each waveform slot is mapped to one of 16 playback channels. The properties of playback channels are reached through the Channel mixer panel. From there it is possible to adjust the channel gain, and the time it takes to fade the channel. Channel fade is triggered by ArrowKey + Function key x, where x is the channel number. ArrowLeft/Right mutes/unmutes the channel. ArrowDown/Up fades in/out the channel. After fade out/in, the channel is muted/unmuted.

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
* Playback channell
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
 * Fade-out time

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
