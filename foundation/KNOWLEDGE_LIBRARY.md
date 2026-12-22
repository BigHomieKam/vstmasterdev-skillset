# Knowledge Library

Recommended references for plugin work, grouped by topic, with honest notes on what each is
good for. Use the references when they are available; do not load a whole library into
context.

## How to use references

- Check before you cite. Never invent the contents of a book or claim a source supports a
  claim without verifying the passage.
- Some documents are previews, demos or third-party summaries. Treat them by their real
  coverage, not their title.
- For APIs, the installed framework source and official documentation are the authority.
  Inspect headers instead of relying on remembered examples.
- Tag claims in plans and docs: source-backed versus recommendation.

## Core references

| Topic | Reference | Notes |
|---|---|---|
| C++ concurrency and memory model | *C++ Concurrency in Action* (Williams) | Lock-free vs wait-free, memory ordering, false sharing, concurrent review questions |
| Modern C++ language | *C++ Primer* (Lippman et al.) | Language reference; older standard only |
| Digital audio theory | *The Art of Digital Audio* (Watkinson) | Gain smoothing, aliasing, dither, measurement and listening |
| Sound design and DSP thinking | *Designing Sound* (Farnell) | Signal-thinking and synthesis chapters; practicals are Pure Data recipes |
| Mixing and production | *Mixing Audio* (Izhaki) | Balance, EQ, compression in musical terms |
| Audio plugin DSP | *Designing Audio Effect Plugins in C++* (Pirkle) | Practical filter, delay, dynamics and plugin chapters |
| Filters and DSP maths | *DAFX* (Zölzer) or *The Audio Programming Book* | Equations and implementation patterns |
| JUCE | Official JUCE documentation and installed source | Verify every class, method and CMake option against the installed version |
| Plugin format validation | Format validator tools (for example `pluginval` for VST3, `auval` for AU) | Objective pass/fail before release |
| Interaction and UX | *The Design of Everyday Things* (Norman), *Don't Make Me Think* (Krug), *Laws of UX* (Yablonski) | Affordances, error prevention, reversibility, usability heuristics |
| Layout and typography | *Grid Systems in Graphic Design* (Müller-Brockmann) | Grid fields, alignment, spacing systems |
| Colour | *Interaction of Color* (Albers) | Colour perception and contrast |
| Visual identity | *Identity Designed: The Process* (Airey) | Branding process and presentation |
| Product and scope | *The Mom Test* (Fitzpatrick) | Finding real user problems before building |

## Gaps to fill on demand

Plugin-format specifics (state formats, host quirks), practical DSP source code, screen
typography and accessibility, release engineering and signing are not covered by a single
book. Verify them against official documentation, the framework source, and your own
measurements.
