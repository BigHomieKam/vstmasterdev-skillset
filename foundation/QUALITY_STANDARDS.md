# Quality Standards

Measurable starting defaults. Override per plugin in `SPEC.md` (state the profile and release bar).

## Interface

- Spacing scale: 4-px base (4, 8, 12, 16, 24, 32, 48). Every x/y/w/h is a token multiple; layout sits on a module grid.
- At most 3 type sizes and 2 weights per plugin. Body text at least 11 px at 100% scale.
- Text contrast at least 4.5:1; large text and meaningful graphics at least 3:1. No state signalled by colour alone.
- Hit targets at least 24×24 px at 100% scale.
- Controls: drag, fine-drag modifier, double-click reset to default, wheel, typed entry with unit parsing, hover value readout, tooltip on every control. Same behaviour on every control of the same type.
- Visual feedback for any action within 100 ms. Anything over 400 ms shows progress.
- UI scaling 75–200% with no clipping or overlap. Zero overlapping bounds (automated check).
- One corner-radius set, one stroke-width set, one shadow style.

## Engineering

- `pluginval` strictness 10 passes. `auval -v` passes (AU).
- Audio thread: zero allocations, locks and syscalls — checked with RealtimeSanitizer (`-fsanitize=realtime`) or an allocation hook in tests.
- ASan and TSan clean on the test suite.
- State round-trip: save → load → save is byte-identical. Old-version presets load.
- Host matrix (minimum): one primary DAW plus one more on each OS you ship.

## Audio

- Sample rates 44.1–192 kHz, block sizes 1–4096 including variable sizes. No change in output beyond float tolerance across block sizes (null test).
- Bypass / neutral settings null to at most −120 dBFS (or exact) where the design allows it.
- Click test: automate each parameter min↔max in one block. No sample-to-sample jump beyond the profile limit, no broadband click in the spectrogram.
- Aliasing: 20 Hz–20 kHz sine sweep at 44.1 kHz through each nonlinear stage. Alias products below the profile target (Effect: −80 dBFS; Lo-fi/creative: documented, intentional).
- 30-minute soak with silence, then a signal: no denormal CPU spike, no drift.
- Level-matched (±0.1 dB) A/B before any "sounds better" claim.

## Performance

- Budgets per profile (48 kHz, 128-sample block, reference machine): Effect at most 3% of one core, Sampler/Randomizer at most 5% at 8 voices, Synth at most 8% at 8 voices, Utility at most 1%. Editor open adds at most 2%.
- Plugin load at most 500 ms. UI message-thread stalls at most 16 ms.
- Before/after median of at least 5 runs for every optimisation.

## Plugin profiles

Set the profile in `SPEC.md`: `effect` · `dynamics` · `sampler/randomizer` · `synth` · `gesture-fx` · `utility/analysis`.
Each profile sets thresholds and auditor weights (for example a sampler weights performance higher; a compressor weights audio higher).

## Release bar

Set the release bar per plugin in `SPEC.md` and move the threshold per profile:

- **Commercial:** no open S1 or S2 defects, every category at least 7, weighted average at least 7.5.
- **Personal/internal:** no open S1 defect, every category at least 6.

Severity: **S1** crash, hang, audio-thread allocation or lock, NaN/Inf output, state or preset not restored, validation failure, data loss, clipping or DC jump at defaults. **S2** major defect with workaround. **S3** minor defect. **S4** cosmetic.
