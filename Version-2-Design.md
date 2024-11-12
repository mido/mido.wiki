_WORK IN PROGRESS_

Please comment in the [dedicated discussion](https://github.com/orgs/mido/discussions/540).

Feel free to ping me ([@rdoursenaud](https://github.com/rdoursenaud)) if you want access to the source [xmind](https://xmind.app/) files showcased below.

## Goals

- [MIDI 2.0](https://www.midi.org/specifications/midi-2-0-specifications) ready

  Not necessarily a full implementation.
  At the very least objects & interfaces designed to be compatible with both MIDI versions.
- [Specifications](https://midi.org/specifications) compliant:
  - Structure
  - Concepts
  - Names
- Cleaner API
  - Immutable objects (`Message`…) when received from port(s) or read from file.
  - [PEP 484](https://peps.python.org/pep-0484/) type hints
  - [PEP 544](https://peps.python.org/pep-0544/) `Protocol` interfaces to make creating your own objects a breeze.
- New objects:
  - Direct instanciation

  ```py
  mido.NoteOn(60)
  ```
  instead of
  ```py
  mido.Message('note_on', note=60)
  ```
  - Convenience objects with human readable status

    ```py
    # Initialization
    note = mido.Note("C4")  # <=> note = 60
    velocity = mido.Velocity("fff")  # <=> velocity = 127
    # assume port is initialized elsewhere
    # Send
    msg1 = mido.NoteOn(note, velocity)
    port.send(msg1)
    sleep(1)
    msg2 = mido.NoteOff(note)
    port.send(msg2)
    ```
- Object oriented interactions:

  _using the same initialization as above_
  ```py
  mido.NoteOn(note, velocity).send(port)
  sleep(1)
  mido.NoteOff(note).send(port)
  ```
- Sensible and customizable defaults
  - Port(s) configuration (filters like SysEx, active sensing…)
  - Velocity
- More decoders
- Better Standard MIDI file (SMF) support including all extensions (Lyric, Device & Program, Language & Display…)
- Maybe:
  - Native modern ports:
    - ALSA rawmidi
    - Microsoft WinRT MIDI 1.0
    - Apple CoreMidi
    - TCP/IP (Socket & RTP MIDI)
    - UART (Serial)
  - New protocols (MIDI 2.0):
    - Unified MIDI Packets (UMP)
    - MIDI Capability Inquiry (MIDI-CI)
  - New file formats:
    - Downloadable Sounds (DLS)
    - eXtended Music Format (XMF)
    - MIDI 2.0:
      - MIDI Clip File
      - MIDI Container File
- [Your suggestion here!](https://github.com/orgs/mido/discussions/540)
- …

## Architecture

### Study

Version 1.x design study including preliminary work on version 2 under the `future` tag:
[![MIDO architecture & the MIDI stack](https://github.com/mido/mido/assets/1210367/71318963-bfc1-41aa-a180-a26f92b5d826)](https://github.com/mido/mido/assets/1210367/71318963-bfc1-41aa-a180-a26f92b5d826)
_For a better view: Right-click > Open in a new tab_
(Updated: 2023-08-25)

## API

### TODO

- 1.x compatibility layer
### Preliminary design

[![MIDI](https://github.com/mido/mido/assets/1210367/167c72a8-6dcf-41d6-8626-caa3375282d0)](https://github.com/mido/mido/assets/1210367/167c72a8-6dcf-41d6-8626-caa3375282d0)
_For a better view: Right-click > Open in a new tab_
(Updated: 2023-08-25)

## Other Upcoming Changes

See https://github.com/mido/mido/milestone/3