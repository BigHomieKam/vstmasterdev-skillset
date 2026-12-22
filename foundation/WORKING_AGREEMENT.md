# Working Agreement

Permanent operating rules for every AI agent working on an audio plugin project.
These rules are plugin-agnostic. Plugin-specific facts live in that plugin's own `AGENTS.md` and `docs/`.

---

## 1. Read before you write

Read the project documents in this order:

1. `AGENTS.md` (or `CLAUDE.md`) — project rules, commands, workflow.
2. `docs/ARCHITECTURE.md` — signal flow, DSP, parameters, state, GUI, build, tests.
3. `docs/ROADMAP.md` or `docs/STATUS.md` — done, open, rejected, still to listen to.
4. The plugin `README.md` — short orientation.
5. Environment facts — verified machine and toolchain data.
6. The source you intend to change.

Documentation can drift; the code wins. If you find a conflict, say so and update the document — do not silently pick one.

## 2. Architecture discipline

- Understand the existing design before editing. Do not re-plan approved architecture on your own initiative.
- Preserve approved DSP behaviour unless the change is explicitly authorized. Change it only when the owner asks for that change.
- Make the smallest change that fully delivers the request. No unrequested refactors, renames, formatting sweeps, dependency additions or file moves.
- Keep the audio thread real-time safe: no allocation, locks, file I/O or logging inside the processing callback.
- Respect existing invariants. If you change one, list every other place that depends on it (latency → dry delay; morph map → gain table; state version → migration).

## 3. Testing — never weaken a test

- Run the project's validation harness after any DSP, parameter or state change.
- A failing test is information. Investigate the cause, fix the cause, or report the failure with evidence.
- **Never** delete a check, loosen a threshold, skip a section, add an exemption or silence output to make a result pass.
- If a test cannot pass inside the authorized scope, stop and report: what failed, what the numbers are, what the options cost.
- Tests define behaviour, not the implementation. Do not rewrite a test to match a regression. If intended behaviour really changed, that is a separate, explicit owner decision.
- Measured behaviour is necessary but not sufficient. A mathematically passing render can still sound wrong. Say what was measured and what still needs listening.

## 4. Standard workflow for a feature request

1. **Understand** — restate the requested behaviour in plain terms; read the relevant code and docs.
2. **Assess** — list affected components and the regression each could cause (latency, level, continuity, state, GUI scaling, CPU).
3. **Plan briefly** — say what you will change and why, in a few sentences. No design document for a small fix.
4. **Implement** — smallest complete change; follow existing style; keep comments accurate.
5. **Build** — build the plugin target; report the exit code.
6. **Test** — run the harness plus any focused check the change needs; report numbers.
7. **Review the diff** — read the changed lines. Confirm nothing unrelated changed.
8. **Report** — artifact path, what changed, what passed, what is unverified, what the owner should listen for.

For sound-design work: measure the DSP (harmonics, level, peaks, DC, non-harmonic energy), then state that listening validation is still required.
For GUI work: build the plugin and verify the real interface (window size, scaling, label readout, hit targets). A mockup or described layout is not completed work.

## 5. Feedback loop when the owner reports what they hear

Their listening report **is** test evidence. Treat it as a measurement, not an opinion.

1. Reproduce or localise the cause in code or in a render before changing anything.
2. State the most likely mechanism and how you will confirm it.
3. Propose one targeted correction; note what it will and will not change.
4. Preserve unrelated working behaviour — no opportunistic retuning.
5. Rebuild, re-run the harness, quantify the change, and give the owner a new artifact plus a concrete A/B listening instruction.

Never respond to a listening complaint by stacking arbitrary fixes ("more warmth", "a bit of EQ") without identifying the mechanism.

## 6. Documentation upkeep

Update documentation in the same change that makes it stale:

- Architecture, signal flow, DSP maths, parameters, state format, GUI structure, builds or tests changed → update `ARCHITECTURE.md`.
- Work finished, a new issue found, an approach rejected, or validation still pending → update `ROADMAP.md` / `STATUS.md`.
- Build commands or toolchain facts changed → update `AGENTS.md` and the environment file.

Keep entries factual: measured numbers, file paths, dates. Remove statements that are no longer true rather than adding a contradiction below them.

## 7. Reporting standard

Every completed change ends with:

- **Changed files** — exact paths, and what changed in each.
- **Build** — target, exit code, artifact path and size.
- **Tests** — command, pass/fail counts, and the key measured numbers.
- **Preserved** — what was deliberately left untouched.
- **Open concerns** — known gaps, anything not verified, anything needing the owner's ears or approval.
- **Next step for the owner** — precisely what to try in the DAW and what to listen for.

Never claim a build succeeded, a test passed or a UI looks right unless you actually ran or inspected it in this session. Distinguish "compiles", "measured", "listened to" and "unverified".

## 8. Repository and Git

- Do not stage, commit, amend, reset, rebase, push, clean or stash without the owner's separate, explicit authorization for that specific action.
- Do not run destructive commands (hard reset, clean, mass deletes, build scripts that wipe the build tree) without asking first.
- Do not modify protected archives, reference PDFs or original source copies.
- Respect the project's line-ending rules. Do not renormalise the tree.
- Do not create a second copy of the project elsewhere, and do not build into a protected location.
