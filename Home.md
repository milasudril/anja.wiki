# Welcome to the anja wiki!

## Properties of a key:
* MIDI note number
* Scancode
* Filename
* Description
* Playback start
* Playback stop
* Playback gain
* Flags:
 - READONLY 0x1
 - GAIN_RANDOMIZE 0x2
 - PITCH_RANDOMIZE 0x4
 - LOOP 0x08
 - SUSTAIN 0x10

If both LOOP and SUSTAIN, stop on next keystroke

## Session properties:
 * Master output level
 * Record directory
 * State flags:
  - ONLINE
  - RECORD
