# VSTMasterDev Skillset

A reusable AI-agent skill set for designing, building, testing and maintaining professional audio plugins (JUCE 8 · C++ · CMake · VST3).

These are the plugin-agnostic parts of the VSTMasterDev workflow: how an agent should investigate, implement, measure, test and report. They contain no plugin-specific code, no local paths and no machine-specific facts.

## What is in this repository

```
vstmasterdev-skillset/
├── skills/                      Agent skills (SKILL.md per role)
│   ├── vst-studio/              Coordinator: lifecycle, pipeline, gates, docs
│   ├── vst-engineering/         C++ / JUCE / CMake / VST3 implementation
│   ├── vst-dsp/                 DSP algorithm design and analysis
│   ├── vst-ui-design/           Interface, UX, visual identity
│   └── vst-qa/                  Testing, debugging, verification, release checks
├── foundation/                  Shared rules every skill points to
│   ├── WORKING_AGREEMENT.md     Read-first, test discipline, feedback loop, reporting
│   ├── DEVELOPMENT_CONSTITUTION.md  Non-negotiable engineering/audio/UI rules
│   ├── QUALITY_STANDARDS.md     Measurable defaults per plugin profile
│   ├── DEVELOPMENT_PIPELINE.md  Stages, gates, owners, short loop
│   └── KNOWLEDGE_LIBRARY.md     Recommended references and honest caveats
└── templates/                   Per-plugin project documents
    ├── AGENTS.md                Project operating rules for agents
    ├── STATUS.md                Current state and next actions (read first)
    ├── SPEC.md                  Product requirements and release bar
    ├── ARCHITECTURE.md          Signal flow, parameters, state, codemap
    ├── DESIGN_SYSTEM.md         Tokens, components, interaction rules
    ├── ISSUES.md                Open defects
    ├── TEST_LOG.md              Builds, tests, measurements
    └── DECISIONS.md             Decisions and rejected approaches
```

## How to use it

### 1. Install the skills

Copy the `skills/` folders into your agent's skill directory:

- **Cline:** `.cline/skills/` in your workspace (or your global Cline skills folder)
- **Claude Code / compatible agents:** `.claude/skills/`

Each skill is one folder containing a `SKILL.md` with `name` and `description` frontmatter. Keep the folder names as they are — the names are the trigger IDs.

### 2. Start a plugin project

Copy the files in `templates/` into the new plugin repository:

- `AGENTS.md` at the repository root (rename to `CLAUDE.md` if your agent reads that)
- the other seven files into `docs/`

Fill in `SPEC.md` and `STATUS.md` first. Keep `STATUS.md` current — it is the first file an agent reads in every session.

### 3. Keep the foundation docs reachable

Skills reference these rules by name:

- `WORKING_AGREEMENT.md` — how to behave on every task
- `DEVELOPMENT_CONSTITUTION.md` — rules that must not be broken
- `QUALITY_STANDARDS.md` — numeric targets
- `DEVELOPMENT_PIPELINE.md` — stage order and gates
- `KNOWLEDGE_LIBRARY.md` — what to read and when

Either keep this repository next to your plugin repositories, or copy `foundation/` into each plugin's `docs/`.

## The core rules (short version)

1. **Read before you write.** Code wins over docs; fix docs that conflict.
2. **Smallest complete change.** No unrequested refactors, renames or dependencies.
3. **Never weaken a test to get green.** Fix the cause or report the failure with numbers.
4. **Listening reports are evidence.** Localise the cause before changing anything.
5. **Measure and listen.** A passing render can still sound wrong; say which was checked.
6. **Never claim what you did not run.** Separate verified, measured, unverified.
7. **Real-time safety is not optional.** No allocation, locks, file I/O or logging in the audio callback.
8. **Do not commit, stage or push without explicit permission.**

## Publishing to GitHub

This folder is a ready repository. From `vstmasterdev-skillset/`:

```bash
git init
git add .
git commit -m "Initial VSTMasterDev skillset"
git branch -M main
git remote add origin https://github.com/<your-account>/vstmasterdev-skillset.git
git push -u origin main
```

Git needs `user.name` and `user.email` set before the first commit. Add a `LICENSE` file of your choice before publishing if you want others to reuse it.

## Scope

Included: process, roles, rules, checklists, standards and document templates that apply to any audio plugin.

Excluded on purpose: plugin-specific DSP maths, parameter tables, build paths, machine details, PDF files and reference books.
