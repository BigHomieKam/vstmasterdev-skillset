# AGENTS.md — <Plugin Name>

Permanent operating instructions for every AI agent working in this repository.
Read this file fully before touching anything, then read the documents it points to.

---

## 1. Workspace rules

- Work only in this repository. Do not read, modify or build inside any protected copy of the project.
- Never stage, commit, amend, reset, rebase, push, clean or stash without the owner's separate, explicit authorization.
- Never run destructive commands without asking first (hard reset, mass delete, build scripts that wipe the build tree).
- Do not edit protected archives or reference documents unless the request is specifically about them.
- Add or update the project's real build commands below once the toolchain is verified.

## 2. Read before you write

In this order:

1. `AGENTS.md` — this file.
2. `docs/ARCHITECTURE.md` — signal flow, DSP, parameters, state, GUI, build, tests. Technical source of truth.
3. `docs/STATUS.md` (and `docs/ROADMAP.md` if present) — done, open, rejected, still to listen to.
4. `README.md` — orientation.
5. Environment facts (verified toolchain and paths).
6. The actual source you intend to change.

The code wins over docs. If you find a conflict, say so and update the document.

## 3. Architecture discipline

- Understand the existing design before editing. Do not re-plan approved architecture on your own initiative.
- Preserve approved DSP behaviour unless the change is explicitly authorized.
- Smallest change that fully delivers the request. No unrequested refactors, renames, formatting sweeps or dependencies.
- Keep the audio thread real-time safe: no allocation, locks, file I/O or logging in the processing callback.
- If you change an invariant, list every other place that depends on it.

## 4. Testing — never weaken a test

- Run the headless validation harness after any DSP, parameter or state change.
- A failing test is information. Fix the cause, or report the failure with evidence and numbers.
- Never delete a check, loosen a threshold, skip a section, add an exemption or silence output to make a result pass.
- Measured behaviour is necessary but not sufficient. Say what was measured and what still needs listening.

## 5. Build and test commands

> Fill in after verifying the toolchain. Use the real exit status; never hide it behind a pipe.

```bash
# Build the plugin
<cmake build command>

# Build the validation harness
<cmake harness command>

# Run the harness; exit 0 means every asserted check passed
<harness path>
```

## 6. Workflow for a feature request

1. **Understand** — restate the requested behaviour in plain terms; read the code and docs.
2. **Assess** — affected components and regression risks (latency, level, continuity, state, GUI scaling, CPU).
3. **Plan briefly** — what changes and why.
4. **Implement** — smallest complete change; follow existing style.
5. **Build** — report the exit code and artifact path.
6. **Test** — harness plus any focused check; report numbers.
7. **Review the diff.**
8. **Report** — changed files, build, tests, preserved, open concerns, next step for the owner.

For sound-design work: measure the DSP, then state that listening validation is still required.
For GUI work: build the plugin and verify the real interface; a mockup is not completed work.

## 7. Feedback loop for listening reports

Treat what the owner hears as test evidence.

1. Reproduce or localise the cause before changing anything.
2. State the likely mechanism and how you will confirm it.
3. Propose one targeted correction.
4. Preserve unrelated working behaviour.
5. Rebuild, re-run the harness, quantify the change, give a new artifact and an A/B listening instruction.

Never stack arbitrary fixes without identifying the mechanism.

## 8. Documentation upkeep

Update docs in the same change that makes them stale: `ARCHITECTURE.md`, `STATUS.md`, `ISSUES.md`, `TEST_LOG.md`, `DECISIONS.md`, and build commands when the toolchain changes. Keep entries factual: numbers, paths, dates.

## 9. Reporting standard

Every completed change ends with: Changed files · Build (target, exit code, artifact, size) · Tests (command, pass/fail, numbers) · Preserved · Open concerns · Next step for the owner.

Never claim a build, test or UI result you did not run or inspect in this session.
