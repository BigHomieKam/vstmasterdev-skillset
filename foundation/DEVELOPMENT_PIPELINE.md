# Development Pipeline

Stages, gates, owners and deliverables for a plugin. Gates block advancement while any
listed criterion is unmet. The owner (the human) approves G0, G1 and G3.

| # | Stage | Owner | Inputs | Deliverables | Acceptance | Docs |
|---|---|---|---|---|---|---|
| 1 | Idea | studio | Pitch | Problem statement | One-sentence problem and user | STATUS |
| 2 | Product strategy | product | Pitch | Competitor scan, differentiation | At least 3 competitors compared; clear "why ours" | SPEC |
| 3 | Feasibility | engineering + dsp | SPEC draft | Risk list, unknowns, licence check | Every High risk has a plan or a cut | SPEC, DECISIONS |
| 4 | Feature spec | product | Above | MoSCoW list, parameter/macro plan, profile, release bar | Must-haves fit in what one build can deliver | SPEC |
| **G0** | **Concept gate** | studio | | | Owner approves SPEC | STATUS |
| 5 | Architecture | engineering | SPEC | Signal flow, threads, parameter table, state/preset plan | Every parameter has ID/range/default/taper/smoothing | ARCHITECTURE |
| 6 | DSP plan | dsp | SPEC, architecture | Algorithms, oversampling, gain staging, test criteria | Every algorithm has a measurable test | ARCHITECTURE |
| 7 | UI/UX plan | ui-design | SPEC | Information architecture, control list, workflows | Every control maps to a SPEC feature | DESIGN_SYSTEM |
| 8 | Visual identity | ui-design | Brand + SPEC | Palette, type, shapes, texture | Passes in-context and grayscale checks | DESIGN_SYSTEM |
| 9 | Mockup | ui-design | 7–8 | Mockup + tokens + component spec | Owner sends "build it" | DESIGN_SYSTEM |
| **G1** | **Design gate** | studio | | | "Build it" received; no open design questions | STATUS |
| 10 | Implementation | engineering (+dsp) | Everything above | One batched build + screenshots | Builds on target platforms; screenshots match mockup | ARCHITECTURE, STATUS |
| 11 | Functional test | qa | Build | Test results | Params, state, presets, automation, MIDI pass | TEST_LOG, ISSUES |
| 12 | DSP verification | qa | Build, DSP plan | Measurements | Profile thresholds met | TEST_LOG |
| 13 | UI/UX audit | auditor (ui-polish) | Build, DESIGN_SYSTEM | Polish report | No open S1/S2 UI issues | audits/, ISSUES |
| 14 | Bug fixing | engineering/dsp | ISSUES | Fixes | Each fix has a reproduction that now passes | ISSUES, TEST_LOG |
| 15 | Regression | qa | Fixed build | Full suite rerun | No previously passing test fails | TEST_LOG |
| **G2** | **Verification gate** | studio | | | No open S1/S2 | STATUS |
| 16 | Performance | engineering | Profile budgets | Before/after numbers | Within budget; null test vs pre-optimisation passes | TEST_LOG, DECISIONS |
| 17 | Product audit | auditor (full) | Release candidate | Scorecards + verdict | Meets release bar; no veto | audits/ |
| 18 | Final polish | ui-design/engineering | Audit findings | Targeted fixes | Audit items closed; regression passes | ISSUES |
| 19 | Release prep | release | Passed candidate | Signed packages, installer, notes, version | Validation strict passes; install test on clean machine | STATUS, TEST_LOG |
| **G3** | **Release gate** | studio | | | All of the above | STATUS |

## Short loop for small changes

For a small change to an existing plugin, do not run all 19 stages. Use:

**plan → implement → QA (+ regression) → gate audit on the touched category.**

## Independent audit

The audit runs in a fresh agent context that receives only the repository, its docs and the
build — never the conversation that produced the work. It re-derives evidence itself
(builds, runs the harness, reads code). Anything it cannot reproduce is scored **unverified**.
Its instructions are adversarial: assume defects exist and search for them; a claim in the
docs is not evidence.

## Release veto (REJECT regardless of score)

Any open S1 defect: crash or hang in a tested host; audio-thread allocation or lock;
NaN/Inf output; state or preset not restored; validation failure; data loss; clipping or a
DC jump at default settings.
