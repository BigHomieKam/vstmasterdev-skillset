# ARCHITECTURE — <Plugin Name>

**Status:** <implemented / draft> · **Verified against source on:** <date>
**Rule:** this document describes the code as it is. If code and document disagree, the code wins — fix the document and say so.

## Signal flow

```
<diagram: input → processing stages → output, with latency compensation>
```

## Parameters

| ID | Name | Range | Default | Unit | Taper | Smoothing | Automation |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## State format

- Save format and version:
- Load / migration rules:
- Programs / presets:

## DSP

- Each stage: equation or approach, ranges, smoothing time, invariants.
- Oversampling, latency and dry alignment:
- Gain staging and level targets:

## GUI

- Design space, window size limits, scaling method:
- Caching / repaint strategy:
- Palette and tokens (see `DESIGN_SYSTEM.md`):

## Build and tests

- Build targets and commands:
- Validation harness sections: what each asserts vs. prints only.
- Assertion count and acceptance criteria that must not be loosened:

## Invariants — check after any DSP change

1. 
2. 

## Codemap

| File | Role | Key symbols |
|---|---|---|
| | | |
