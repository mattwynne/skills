# Skills

Reusable instructions for coding agents, covering testing, design, workflow improvements, and writing. Browse the skills below, then install the ones that suit your work.

## Included skills

| Skill | Description |
| --- | --- |
| [kaizen-note](skills/kaizen-note/SKILL.md) | Record a problem with your workflow or tools so it can be investigated and fixed. |
| [kaizen-fix](skills/kaizen-fix/SKILL.md) | Investigate and resolve improvement notes in `docs/kaizen`. |
| [kaizen-jfdi](skills/kaizen-jfdi/SKILL.md) | Record a workflow problem and work through the fix straight away. |
| [ensemble-review](skills/ensemble-review/SKILL.md) | Get independent reviews from Claude, Codex, and Gemini, then bring their findings together. |
| [simplify](skills/simplify/SKILL.md) | Review code or writing changes to remove unnecessary complexity, duplication, or words. |
| [bdd-discovery](skills/bdd-discovery/SKILL.md) | Explore behaviour, rules, examples, open questions, and scope before writing Gherkin scenarios. |
| [bdd-formulation](skills/bdd-formulation/SKILL.md) | Write or review Gherkin scenarios that document how the software should behave. |
| [ubiquitous-language](skills/ubiquitous-language/SKILL.md) | Agree the words for your domain with the people who use them, one term at a time, grouped by bounded context. |
| [context-map](skills/context-map/SKILL.md) | Draw a hand-drawn map of how a project's bounded contexts depend on each other. Install it with `sketch`. |
| [sketch](skills/sketch/SKILL.md) | Draw diagrams as hand-drawn SVG sketches from a small JSON file, so anyone can redraw them later in the same style. |
| [exploratory-testing](skills/exploratory-testing/SKILL.md) | Explore the software with a clear testing goal and report what you find. |
| [writing-tests](skills/writing-tests/SKILL.md) | Choose useful test coverage and keep feedback fast by isolating decisions from external machinery. |
| [distill-design-heuristics](skills/distill-design-heuristics/SKILL.md) | Turn a team's real design decisions into practical guidelines for future work. |
| [writing-adrs](skills/writing-adrs/SKILL.md) | Think through architectural decisions with the people involved, then document and review the trade-offs. |
| [writing-prose](skills/writing-prose/SKILL.md) | Make prose clearer, more direct, and easier to read. |
| [documentation-cleanup](skills/documentation-cleanup/SKILL.md) | Keep documents focused, remove duplicated history and explain the current system rather than past changes. |
| [talking-to-humans](skills/talking-to-humans/SKILL.md) | Explain work in plain, concrete language without assuming the reader shares the agent’s context. |

## Install skills

Each skill lives in `skills/<skill-name>/`. Install the whole directory, not just `SKILL.md`, so any supporting files are included.

Copy and paste this prompt into your coding agent:

```text
Browse https://github.com/mattwynne/skills and read the SKILL.md files in
its skills directory. Give me a short summary of each skill, then ask
which one or more I'd like to install. Wait for my choice before installing.

Confirm which coding agent I use and whether I want the skills available
in all projects or just the current project. Use that agent's supported
skills location and install each selected skill's whole directory,
including any supporting files. Ask before replacing an existing skill.
Tell me what you installed, where it lives, and how to use it.
```

## Evaluations

[Run a real-session comparison with Pi](evals/README.md): continue two copies of a recorded coding session, load the skill before one reply, and compare the results. The redacted session, case configuration, skill and references are included.

With Bash, `jq`, Pi and model credentials:

```sh
./evals/replay-session.sh evals/memba-progress.json
```

[Supporting cases and a rubric](evals/talking-to-humans.md) cover particular language problems and grader calibration.
