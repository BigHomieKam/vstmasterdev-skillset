# VST Development Constitution

Rules that apply to every plugin in the VSTMasterDev workflow. Skills reference sections
by letter (for example "Constitution §B3") instead of repeating them.

---

## §0 Honesty (applies to everything)

- **0.1** Never say "tested", "verified", "thread-safe", "no artifacts" or "faster" without naming the evidence (test name, measurement, file). Otherwise write "unverified".
- **0.2** Every report separates **Verified / Assumed / Not checked**.
- **0.3** Compiling ≠ working ≠ professional.

## §A Engineering integrity

- **A1** Audio thread: no allocation, no locks, no file or network I/O, no logging, no blocking waits, no unbounded loops. Communication only via atomics, preallocated lock-free FIFOs, or snapshot pointers swapped from another thread.
- **A2** Read before editing. Find callers and dependents first. Change the smallest surface that solves the problem.
- **A3** Preserve parameter IDs, state format and preset compatibility unless a documented migration exists.
- **A4** Ownership via RAII and smart pointers. No raw `new`/`delete` in application code. No background job captures a raw `this`. Never force-kill threads.
- **A5** No new abstraction without a second real use.
- **A6** Concurrency changes start with `seq_cst` and get relaxed only with justification.

## §B Audio quality

- **B1** Every user-facing continuous parameter that affects gain, filter coefficients, delay time or pitch is smoothed. The smoothing time is stated in the DSP plan.
- **B2** No discontinuities from parameter changes, preset loads, bypass, voice steal, loop points or buffer-size changes. Use crossfades or ramps.
- **B3** Predictable gain staging: unity at default settings unless the plugin's purpose is gain. Output ceiling and auto-gain behaviour are documented.
- **B4** Nonlinear processes are oversampled or otherwise anti-aliased to the profile's aliasing target.
- **B5** Feedback paths have DC blocking. Recursive and decaying paths have denormal protection.
- **B6** No NaN or Inf ever reaches the output (guarded and tested).
- **B7** Quality-for-CPU trade-offs are written in `DECISIONS.md` with the measured cost of both options.

## §C UI/UX integrity

- **C1** Every element has a stated purpose in the component spec. Delete what does not.
- **C2** All geometry comes from design tokens (spacing scale, sizes, radii, colours, type). No magic numbers in paint code.
- **C3** Interaction is conventional, identity is distinctive.
- **C4** State is never shown by colour alone.
- **C5** Every action is reversible or confirmed (undo, A/B, randomise-with-undo).
- **C6** Avoid modes. Where unavoidable, the current mode is always visible.
- **C7** Established design decisions in `DESIGN_SYSTEM.md` change only through `DECISIONS.md`.

## §D Performance

- **D1** No optimisation claim without before/after numbers on the same machine and settings (median of at least 5 runs).
- **D2** Real-time reliability beats average CPU.
- **D3** Do not trade readability for unmeasured gains.
- **D4** Disk, decoding and scanning stay off the audio and message threads.

## §E Development discipline

- **E1** Batch changes. Settle concept → mockup → "build it" → one build → real screenshots.
- **E2** Every fix gets a regression test or a written reproduction in `TEST_LOG.md`.
- **E3** Update the relevant `docs/` file in the same change. `STATUS.md` always reflects reality.
- **E4** The skill that creates something never gives the final verdict on it.
