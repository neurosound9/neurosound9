# Hi, I'm neurosound 👋

I'm an experienced audio engineer with more than 10 years in the industry and over 20 million streams, working in Pro Tools, Reaper, Studio One and Ableton.

## TORCH: a multi-user DAW
<a href="https://github.com/neurosound9/Torch"><img src="https://raw.githubusercontent.com/neurosound9/Torch/main/resources/icon.png" width="96" align="right" alt="TORCH logo"></a>

[TORCH](https://github.com/neurosound9/Torch) is a digital audio workstation in which several people
record, edit and mix in one project at the same time, on a local network or over the internet.
It is written in C++20 with JUCE and Tracktion Engine.

- Shared editing, transport, mixer and plugin windows in real time, or a view of your own
- Encrypted direct connection by invite, with no server or VPN to set up
- Recording from a colleague's input
- Video chat in the project: everyone can share camera and screen (screen in up to 1080p), with voice and text chat
- AI assistant by voice or text: controls tracks, mixer, plugins, MIDI and rendering. Works with a local model in LM Studio, Claude Code, ChatGPT or Claude, and is open to other AI programs over MCP
- VST3 and ARA hosting; SYNC delivers the finished sound of plugins you don't have
- Import from Pro Tools, Reaper, Ableton Live, Studio One, FL Studio and Cubase (.dawproject), export to AAF
- New in 0.36.1 to 0.36.6: Rack with layers, tempo-synced loops and warp markers, plugin manager, smoother screen sharing, measuring by the assistant
- **TouchDesigner** plugins: sound, notes, bar and mixer state of every track, also over the network, and video back into the chat

Website: **[neurosound9.github.io/torch](https://neurosound9.github.io/torch/)**

Windows 64-bit, GPLv3 or later: **[Releases](https://github.com/neurosound9/Torch/releases)** ·
**[Manual](https://github.com/neurosound9/Torch/blob/main/docs/MANUAL.md)**

## Neuro Audio: plugins for mixing and mastering
I build plugins for my own workflow, together with Claude, using JUCE.
The idea is simple: tools for mixing and mastering with a transparent
signal path. They don't color the sound unless coloring is the whole point
of the plugin. Many similar tools are expensive, awkward to use or
unpredictable, so I'm making ones that are affordable, convenient and
predictable, with a clean and pleasant interface.

Website: **[neurosound9.github.io](https://neurosound9.github.io)**

| Plugin | What it does |
|---|---|
| [Neuro8Q](https://github.com/neurosound9/Neuro8Q) | 8-band parametric EQ, zero-latency and linear-phase modes |
| [NeuroMS](https://github.com/neurosound9/NeuroMS) | Mid/Side EQ: two Neuro8Q windows and a Mid/Side balance knob |
| [Neuro8DynQ](https://github.com/neurosound9/Neuro8DynQ) | 8-band dynamic EQ with external sidechain and M/S mode |
| [NeuroComp](https://github.com/neurosound9/NeuroComp) | Clean compressor, sidechain filter, M/S mode, lookahead |
| [NeuroLimiter](https://github.com/neurosound9/NeuroLimiter) | Look-ahead limiter with true peak, oversampling and LUFS meters |
| [NeuroClipper](https://github.com/neurosound9/NeuroClipper) | Clipper with hard/soft shapes, oversampling, before/after peak and LUFS meters |
| [NeuroDeEss](https://github.com/neurosound9/NeuroDeEss) | Split-band de-esser with listen mode and lookahead |
| [NeuroGate](https://github.com/neurosound9/NeuroGate) | Transparent gate / downward expander with lookahead and MIDI trigger |
| [NeuroTransient](https://github.com/neurosound9/NeuroTransient) | Transient shaper: attack and sustain, 1 or 3 bands |
| [NeuroTrig](https://github.com/neurosound9/NeuroTrig) | Drum trigger: detects hits, mixes or replaces them with your samples, MIDI export |
| [NeuroDrive](https://github.com/neurosound9/NeuroDrive) | Six-module saturation and distortion multi-effect, oversampling, auto gain |
| [NeuroMod](https://github.com/neurosound9/NeuroMod) | Six-module modulation multi-effect: chorus, flanger, phaser, tremolo, vibrato, ring mod |
| [NeuroHaPan](https://github.com/neurosound9/NeuroHaPan) | Auto-pan that moves sound around the listener, with distance, air absorption and Doppler |
| [NeuroVerb](https://github.com/neurosound9/NeuroVerb) | Plate / room / hall reverb with tail EQ |
| [NeuroDelay](https://github.com/neurosound9/NeuroDelay) | Stereo / ping-pong delay with tempo sync, in-loop filters and ducking |
| [NeuroAnaly](https://github.com/neurosound9/NeuroAnaly) | Analyzer: spectrum, spectrogram, vectorscope, LUFS, true peak, K-System, comparison between instances |
| [NeuroAmp](https://github.com/neurosound9/NeuroAmp) | Neural amp loader (.nam models) with cabinet impulse responses, tone controls and an optional online library |
| [NeuroGrain](https://github.com/neurosound9/NeuroGrain) | Granular sampler effect |
| [NeuroTriarch](https://github.com/neurosound9/NeuroTriarch) | Paraphonic semi-modular synthesizer with a rack of up to 15 modules |
| [NeuroS38](https://github.com/neurosound9/NeuroS38) | Duophonic analogue-style synthesizer |

All plugins are VST3 for Windows 64-bit. The effects have presets and MIDI learn.

## Goals
- Native **AAX** builds for Pro Tools (planned)

## Contact
GitHub: [neurosound9](https://github.com/neurosound9)
