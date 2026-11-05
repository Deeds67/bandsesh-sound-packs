# BandSesh sound packs

The recorded instruments the BandSesh app offers on its Sounds screen, as the app downloads
them: each pack trimmed and mapped from a free sample library. Every pack keeps its library's
licence; the CC-BY packs credit their authors as their licence asks.

| Pack | Id | Licence | Credit | Download |
|---|---|---|---|---|
| Strat HSS | `freepats.electric-guitar-FSBS-direct` | CC0-1.0 | — | 105 MB |
| Metal kit | `freepats.muldjordkit` | CC-BY-4.0 | MuldjordKit by Lars Muldjord (www.muldjord.com, www.drumgizmo.org); FreePats stereo version by roberto@zenvoid.org. Licensed under CC BY 4.0. | 96 MB |
| Rusty rock kit | `karoryfer.big-rusty-drums` | CC0-1.0 | — | 232 MB |
| 5-string bass | `karoryfer.black-and-blue-basses` | CC0-1.0 | — | 231 MB |
| Green and Black hollowbodies | `karoryfer.black-and-green-guitars` | CC0-1.0 | — | 208 MB |
| SG-style | `karoryfer.emilyguitar` | CC0-1.0 | — | 45 MB |
| Jazz bass | `karoryfer.growlybass` | CC0-1.0 | — | 87 MB |
| Picked bass | `karoryfer.pastabass` | CC0-1.0 | — | 119 MB |
| Jazz archtop | `karoryfer.shinyguitar` | CC0-1.0 | — | 66 MB |
| Trashy indie kit | `karoryfer.unruly-drums` | CC0-1.0 | — | 238 MB |
| Vintage kit | `sfzinstruments.DrumGizmo.DRSKit` | CC-BY-4.0 | DRSKit by Lars Muldjord and Bent Bisballe Nyeng (DrumGizmo, www.drumgizmo.org) with Jes Eiler of DRSDrums; SFZ mapping by kinwie. Licensed under CC BY 4.0. | 66 MB |
| Studio kit | `sfzinstruments.WilkinsonAudio.NakedDrums` | CC-BY-4.0 | Naked Drums © Wilkinson Audio 2016; SFZ version by kinwie. Licensed under CC BY 4.0. | 243 MB |
| Jazz club kit | `sfzinstruments.virtuosity_drums` | CC0-1.0 | — | 133 MB |

The recordings are in this repository's releases, one zip per pack.

## What a pack holds

- `manifest.json`: the pack's name, version, licence (the library's own licence text) and its
  instruments, each with its role, range and articulations.
- `<instrument>.json`: the instrument's regions: which recording plays for which key, velocity
  layer and take, with its gain and pan.
- `<instrument>.pcm` (in the release zip): its recordings, 16-bit little-endian PCM at 48 kHz,
  interleaved, end to end, as the regions' offsets index them.

Packs are built with `scripts/build-sound-pack.py` from the recipes in `scripts/packs/` in the
app's repository, from the libraries each manifest names.
