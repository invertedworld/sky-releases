# Sky

Sky is a mastering processor that adds width and a sense of space to a finished stereo mix,
mainly in the upper frequencies, without audible reverberation. Above a set frequency it
adds a dense, decorrelated copy of the mid signal, mostly as side signal, confined to the
first few tens of milliseconds after each sound. Energy in that interval is heard as width
and spaciousness rather than as a separate reflection or a reverberant tail. The unprocessed
signal passes through unchanged, and the result remains compatible with mono.

The display shows, at each frequency, where the input lies between left and right and,
in amber, what Sky adds, together with the correlation of the output.

This repository is where Sky releases are published. **[Download the latest
release](../../releases/latest).**

![Sky](images/sky.png)

## Features

- **Amount** sets the level of the added signal, and **Threshold** the frequency above
  which it is added, with a slope of 6, 12 or 24 dB per octave.
- **Size** sets the time over which the added signal is spread, from 5 to 40 ms.
- **Centre** sets how much of the added signal remains in the centre, **Air** lifts its
  highest frequencies, and **Source** blends in the side signal of the input.
- **Transients** reduces the added signal at each onset, **Adaptive** reduces it in bands
  that are already wide, and **Guard** keeps it below the level at which it would be heard
  as a separate sound.
- **Tail** adds a short, diffuse continuation where more space is wanted.
- **Mono safe** keeps the mono sum unchanged, and **Auto gain** keeps the loudness constant.
- **Delta** plays only what Sky adds, and **Mono** plays the mono sum.
- Factory presets, and user presets saved as files.
- No latency is added.

## Requirements

- macOS 11 or later, on Apple silicon or Intel; or 64-bit Windows 10 or later.
- A host that loads Audio Units (macOS), VST3 or AAX plug-ins: Logic Pro, Pro Tools,
  Ableton Live, Cubase, REAPER, Studio One and others.

## Installation

On macOS the installer, a `.pkg` file, installs Sky for all users:

- the Audio Unit in `/Library/Audio/Plug-Ins/Components`;
- the VST3 in `/Library/Audio/Plug-Ins/VST3`;
- the AAX in `/Library/Application Support/Avid/Audio/Plug-Ins`.

Any format may be left out by choosing **Customize** in the installer. The installer is
signed with a Developer ID and notarised by Apple.

On Windows the installer, an `.exe` file, installs:

- the VST3 in `C:\Program Files\Common Files\VST3`;
- the AAX in `C:\Program Files\Common Files\Avid\Audio\Plug-Ins`.

Either format may be left out in the installer. The installer and the plug-ins are signed.
Hosts should be closed before it is run.

## Trial and licence

Without a licence, Sky runs in full, but a short tone sounds every 30 seconds of audio. To
activate it, enter the e-mail address to which the licence was issued and the licence token
in the panel that opens with the plug-in, or later from the settings button at the right of
the header. Activation takes place offline and covers every Sky instance on that user
account.

## Removal

On macOS, delete `Sky.component` from `/Library/Audio/Plug-Ins/Components`, `Sky.vst3`
from `/Library/Audio/Plug-Ins/VST3` and `Sky.aaxplugin` from
`/Library/Application Support/Avid/Audio/Plug-Ins`. On Windows, remove Sky from
**Settings > Apps > Installed apps**.

---

© Mark Hammond. All rights reserved.
