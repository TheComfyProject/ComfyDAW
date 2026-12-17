<div align="center">

# ComfyDAW

**English** · [日本語](README.ja.md)

**A full DAW in a single HTML file.**

Channel Rack, Piano Roll, Playlist, and Mixer with seven built-in
effects, synthesized in your browser. No account, no install, no
server. Works fully offline.

[![Version](https://img.shields.io/badge/version-v1.0-blue)](https://github.com/TheComfyProject/ComfyDAW/releases/tag/v1.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyDAW/)

### [TRY IT ONLINE](https://thecomfyproject.github.io/ComfyDAW/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyDAW/releases/latest)

![ComfyDAW](docs/screenshots/comfydaw.png)

</div>

## Highlights

- **Single file**: the whole app is one self-contained HTML file with no CDN dependencies; it runs fully offline from a local file, and sounds are synthesized in the browser with the Web Audio API (no bundled sample library)
- **Channel Rack / step sequencer**: 16 or 32 steps per pattern, per-step velocity, pan and pitch, swing, mute/solo, and synthesized channels (kick, clap, hats, bass, lead, pad, pluck).
- **Piano Roll**: note editing with velocity/pan/pitch graph editor, note labels, slide notes, scale highlighting, chord detection, chord stamp, arpeggiator, strum, quantize and randomize tools.
- **Playlist**: pattern, audio and automation clips on multiple tracks, snap settings, loop region, time markers, zoom, and drag-and-drop audio file import.
- **Mixer**: master plus insert tracks (more can be added), volume, pan, stereo separation, polarity/swap, 3-band EQ, sends and sidechain routing, and up to 25 effect slots per track.
- **Built-in effects**: ComfyComp (compressor with 11 algorithm presets), ComfyPitch (pitch correction and formant/harmony modes), Parametric EQ (7 bands), ComfyVerb (convolution reverb with generated impulse responses), ComfyDelay (stereo feedback delay with ping-pong), ComfyMaximizer (saturation + compression) and ComfyTransient (parallel dynamics for attack/body control).
- **Preset Explorer**: a 2D map of built-in synth presets (ComfySynth, ComfyFM, ComfyAdditive, ComfyAnalog) with hover audition, pinning, favorites and a proximity list. Presets are parameter sets (voice type, cutoff, volume, pan) for the built-in synth voices. Click selects and auditions; double-click loads. All presets are included; nothing is locked or sold separately.
- **Browser**: built-in synth presets, a small MIDI pattern library, imported audio and captured audio, with search, tags and favorites.
- **ComfyCapture**: keeps a rolling buffer of the last 60 seconds of master output and saves it as a WAV into the Browser when you capture.
- **ComfyAssistant**: a simple rule-based command helper (not an AI model and not connected to any service). It understands a fixed set of commands such as generating a trap/house/DnB/lo-fi beat, building chords, setting BPM, mastering and splitting patterns.
- **Stem Split**: sorts your existing step and note data into six groups (Vocals, Drums, Bass, Guitar, Piano, Other) based on channel type, name and pitch, and routes each group to its own playlist and mixer track. This is note-data organization only. It does **not** separate a mixed audio recording into stems.
- **Projects and export**: save/open projects as `.comfydaw.json`, export MIDI, and export WAV. A demo project ("Cobalt Jack", a 130 BPM deep / jackin house track in F minor with a 32-bar arrangement) is loaded on start; Pattern 1 is the full groove for PAT mode and the remaining patterns are the layers the SONG arrangement is built from.

## What is new in v1.0

First release of ComfyDAW: Channel Rack, Piano Roll, Playlist, and Mixer in one HTML file, seven built-in effects, Preset Explorer, ComfyCapture, ComfyAssistant, and Stem Split, with the demo project "Cobalt Jack" (130 BPM deep / jackin house in F minor, 32-bar arrangement) loaded on start.

## Getting Started

### Option 1: Use it online

Open the [live demo](https://thecomfyproject.github.io/ComfyDAW/) in a modern browser and start making music.

### Option 2: Download and run locally

Download `ComfyDAW.html` from the [latest release](https://github.com/TheComfyProject/ComfyDAW/releases/latest) and open it in a modern browser. There is no build step, no account, and no server. Everything works offline, including from a local file.

## How It Works and Privacy

The app is one self-contained HTML file. It loads no scripts, fonts, or styles from a CDN and makes no network requests, so it works fully offline once you have the file. Sounds are synthesized in the browser with the Web Audio API; there is no bundled sample library.

Nothing is uploaded anywhere. Projects are saved as `.comfydaw.json` files on your own device when you export them.

## Known Limitations

- ComfyPitch estimates pitch by autocorrelation and shifts it with a modulated-delay pitch shifter. It works best on monophonic material and can sound artificial on complex or polyphonic audio. It is not a studio-grade vocal tuner.
- WAV export renders through the same mixer path as playback (track volume, pan, 3-band EQ, effect slots, sends, stereo separation, polarity/swap and the master limiter), including automation clips and imported audio clips with their fades and gain. Two analyser-driven behaviors cannot run in an offline render: ComfyPitch pitch detection (its harmony/choir/robot/arp and formant settings still apply, with zero detected correction) and ComfyComp adaptive attack/release. Audio clips whose audio data is not loaded in the current session are skipped and reported in the export toast. SONG export renders the arrangement once up to the last clip end (plus an effect tail); the loop region and metronome are playback-only.
- MIDI export writes the active pattern in PAT mode. In SONG mode it follows the playlist arrangement (clip position, length, looping, slice offset, mute/solo). Audio and automation clips are not exported to MIDI.
- Imported and captured audio are embedded into the project file as WAV data, so audio clips still sound after reopening. This makes project files larger; very long imports make very large files.
- Sidechain ducking (send routing and ComfyComp Ext. Sidechain) runs during playback. WAV export does not apply the ducking envelope.
- There is no microphone recording (the record button records notes you play on the typing keyboard or Piano Roll keys into the active pattern), no VST/AU plugin hosting, and no time-stretching of audio clips.
- The load meter is an estimate derived from active voices, not a measured CPU value.
- Desktop layout is the target. Small screens work but are cramped.

## Version

- v1.0 (current)

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

ComfyDAW is an independent project by TheComfyProject. It is not affiliated with, endorsed by, or connected to Image-Line.
