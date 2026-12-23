# Raw parameter values

Envelopes (`set_clip_envelope`) always take raw values, and some third-party plugins
ignore or misread `display` strings in `set_device_parameters` (Valhalla ignored them;
UADx Galaxy read "372" as its 0–10 knob). Use these mappings, measured in Live 12.4
(2026-12), and measure new ones with the method at the end.

## Live mixer and stock devices

| Control | Raw value |
|---|---|
| Track volume | 0.85 = 0 dB, 0.625 = −9, 0.5 = −14, 0.238 = −30 |
| Send | 1.0 = 0 dB, 0.75 = −10, 0.70 = −12, 0.5 = −20, 0 = −inf |
| Pan | 0.5 = centre (0–1) |
| Mixer envelope indices (`device_index: -1`) | 0 volume, 1 pan, 2 track on, 3+ sends A, B, C… |
| Utility Output | dB / 35 (range −1 to 1), e.g. −2 dB = −0.057 |
| Drift Volume (param 64) | 0.5 = −6 dB |
| Drift LP Freq | ln(f / 20) / ln(1000) |

## Tropik plugins (jena)

| Control | Raw value |
|---|---|
| Werden Cutoff | log10 f piecewise: 20 Hz = 0, 100 Hz = 0.2512, 1 kHz = 0.4705, 10 kHz = 0.8406, 20 kHz = 1 |
| Werden Resonance | percent / 110 |
| Werden Mode | LP 0, HP 0.333, BP 0.667 |
| Werden LFO Shape | Sine 0, Triangle 0.2, Saw 0.4, Square 0.6, S&H 0.8, Drift 1.0 (set by value; "Drift" by name fails) |
| Werden LFO Sync | Free 0, 1/16 0.143, 1/8 0.286, 1/4 0.429 … (8 steps) |
| Werden LFO Depth, Env Depth | (percent + 100) / 200 |
| Fragment Seed | Cantor 0, Tresillo 0.2, Palindrome 0.4, Golden 0.6, Limping 0.8, Custom 1.0 |
| Fragment Sync | Free 0, 1 bar 0.667 (7 steps) |
| Fragment Ratio | 1/4 0.333, 1/6 0.667 |
| Fragment Span | ((ms − 5) / 7995)^0.3, e.g. 1983 ms = 0.6577, 97.1 ms = 0.2621 |
| Fragment Depth | 2 = 0.25 |
| Fragment Feedback, Mix | percent / 100 |
| Fragment Note | E3 = 0.389 (by value; a note name fails) |

## Third-party plugins

**Valhalla VintageVerb** (ignores display strings; set by value)

| Control | Raw value |
|---|---|
| Mix, ModDepth | percent / 100 |
| Decay | non-linear: 0.3 = 1.42 s, 0.4 = 3.41 s, 0.5 = 7.0 s, 0.535 ≈ 8.7 s, 0.6 = 12.75 s, 0.8 = 33 s, 1.0 = 70 s |
| PreDelay | 0.2 = 11.9 ms, 0.3 = 30.5, 0.4 = 59.6, 0.5 = 100, 0.6 = 153, 0.8 = 298, 1.0 = 500 |
| ModRate | 0.1 + 9.9 × v Hz |
| LowCut | 10 + 1490 × v Hz (200 Hz = 0.1275) |
| HighCut | 0.5 = 6000 Hz |
| ReverbMode | 0 Concert Hall, 0.1 Plate, 0.2 Chamber, 0.3 Ambience, 0.4 Sanctuary, 0.5 Smooth Plate, 0.6 Smooth Random, 0.7 Chaotic Chamber, 0.8 Cathedral |

**UADx Galaxy Tape Echo** (display strings work for most controls)

| Control | Raw value |
|---|---|
| Echo Rate ms | despite the name, a 0–10 knob: raw × 10 |
| Head Sel, Feedback, Echo Vol, Rev Vol, Bass, Treble | display strings work ("9", "4", "-2") |

## Measuring a new mapping

The display returned by `set_device_parameters` can lag one call behind, so read it
back with a separate `get_device_parameters` call. Sample a control at
0, 0.1 … 1.0 and fit the curve:

```python
for v in (0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.8, 1.0):
    set_device_parameters(track_index=t, device_index=d, values=[{"name": name, "value": v}])
    shown = get_device_parameters(track_index=t, device_index=d)  # then read name's display_value
```

Add what you measure to this file.
