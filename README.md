# TBox: transceiver companion box

A shack interface box between a pair of operator headsets and a ham
transceiver: two mixable microphone channels, dual stereo headphone
outputs, an isolated stereo line out, PTT inputs with selectable override,
and a generic rig connector with rig-specific cables.

| Path | What |
|---|---|
| `DESIGN.md` | requirements and design decisions |
| `kicad/` | the KiCad project |
| `tools/` | checking and generation scripts (`uv run --script`) |
| `reviews/` | design reviews |
| `third_party/` | reference datasheets |

Designed in KiCad 10. Custom symbols, footprints and 3D models come from
[kicad_libs](https://github.com/charlieh0tel/kicad_libs): clone it (with
`git-lfs`) and set the KiCad path variable `CH_KICAD` to the clone.

Split out of [ee_stuff](https://github.com/charlieh0tel/ee_stuff) with history.
