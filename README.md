# Skills

Agent skills for planning, implementing, reviewing and writing with coding agents. They are small, composable, and work with any model.

Skills are organised by **who invokes them** and **what they do**:

- `skills/user-invoked/<category>/`: you run these by typing `/<name>`. Categories: `chat`, `plan`, `implement`, `write`, `setup`.
- `skills/agent-invoked/<category>/`: the agent picks these up on its own when a task fits, and you can type them too. Categories: `design`, `code`, `test`, `research`, `write`, `setup`.

Not sure which skill to use? Run `/tell-me`.

## Installation

### 1. Get the skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add mukuldevbudania/skills
claude plugin install mukuldevbudania-skills@mukuldevbudania
```

Updates itself by default.

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mukuldevbudania/skills
codex plugin add mukuldevbudania-skills@mukuldevbudania
```

Updates itself at startup.

</details>

<details>
<summary><strong>GitHub Copilot (CLI and VS Code)</strong></summary>

```bash
copilot plugin marketplace add mukuldevbudania/skills
copilot plugin install mukuldevbudania-skills@mukuldevbudania
```

Then, once, add to `~/.copilot/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "mukuldevbudania": { "source": { "source": "github", "repo": "mukuldevbudania/skills" }, "autoUpdate": true }
  }
}
```

In VS Code, run **Chat: Install Plugin From Source** and enter `https://github.com/mukuldevbudania/skills`. It updates daily.

</details>

<details>
<summary><strong>Gemini CLI (manual updates)</strong></summary>

```bash
gemini skills install https://github.com/mukuldevbudania/skills.git --path skills/user-invoked
gemini skills install https://github.com/mukuldevbudania/skills.git --path skills/agent-invoked
```

Re-run both commands to update.

</details>

<details>
<summary><strong>Any other agent, or editable files (manual updates)</strong></summary>

```bash
npx skills@latest add mukuldevbudania/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

When the installer asks which skills to take, include `setup-skills`. To update, run `npx skills@latest update`, and re-run `add` to pick up new skills.

</details>

<details>
<summary><strong>Local symlinks</strong> (from a clone of this repo)</summary>

```bash
scripts/link-skills.sh
```

Links every skill into `~/.claude/skills` and `~/.agents/skills`. A `git pull` keeps them current; re-run the script after adding, removing or renaming a skill.

</details>

### 2. Run `/setup-skills`

Run it once per repo. It asks which issue tracker you use (GitHub, GitLab, local files, or anything else you describe), which labels you apply when triaging (`/gh-triage` uses them), and where to save the docs the skills create.

## How the skills fit together

The main build flow:

1. **Align**: `/brainstorm`, or `/gh-sharpen-design` to also record a glossary and ADRs as you go.
2. **Plan**: `/create-spec` turns the conversation into a spec, then `/create-tasks` breaks it into tickets with blocking edges. For work too big for one session, `/disambiguate` maps the open decisions first.
3. **Build**: `/gh-implement` for one ticket or a small change, `/gh-orchestrate` to build a whole spec with parallel subagents. Both use `gh-tdd` and finish with `gh-code-review`.
4. **Hand off**: `/compact-n-save` writes a handoff document, `/save-n-run` starts a background agent with it.

Reach for these any time: `gh-deep-dive` for hard bugs, `gh-prototype` to settle a design question, `gh-research` for facts from primary sources, and `/gh-refactor` every few days to find architecture worth deepening.

## Reference

Skills live in `skills/<invocation>/<category>/<name>/`. **User-invoked** skills run only when you type them (e.g. `/brainstorm`). **Agent-invoked** skills can also be picked up by the agent on its own when a task fits.

## User-invoked

### chat

- **[ask-someone](./skills/user-invoked/chat/ask-someone/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for the one person who can (filled in async, or together over a meeting).
- **[compact-n-save](./skills/user-invoked/chat/compact-n-save/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[create-guide](./skills/user-invoked/chat/create-guide/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[gh-analyse-session](./skills/user-invoked/chat/gh-analyse-session/SKILL.md)**: Suggest improvements to the coding agent's environment (navigation, automated checks, coding standards, steering files, tooling) after a session, most severe first.
- **[tell-me](./skills/user-invoked/chat/tell-me/SKILL.md)**: Ask which skill or flow fits your situation. A router over the user-invoked skills in this repo.
- **[what-what](./skills/user-invoked/chat/what-what/SKILL.md)**: Fire this the moment a message doesn't land. The agent re-pitches it with the context you're missing, in plain English, using your `GLOSSARY.md` vocabulary.

### plan

- **[brainstorm](./skills/user-invoked/plan/brainstorm/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved.
- **[create-spec](./skills/user-invoked/plan/create-spec/SKILL.md)**: Turn the current conversation into a spec and publish it to the issue tracker.
- **[create-tasks](./skills/user-invoked/plan/create-tasks/SKILL.md)**: Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges, whether as text in a local file or as native blocking links on a real tracker.
- **[create-workflow-spec](./skills/user-invoked/plan/create-workflow-spec/SKILL.md)**: Grill yourself into implementable workflow specs over multiple sessions, using the current directory as a stateful workspace. User-invoked.
- **[disambiguate](./skills/user-invoked/plan/disambiguate/SKILL.md)**: Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on the issue tracker, resolved one at a time until the way to the destination is clear.
- **[gh-refactor](./skills/user-invoked/plan/gh-refactor/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[gh-sharpen-design](./skills/user-invoked/plan/gh-sharpen-design/SKILL.md)**: Grilling session that also builds your project's domain model, sharpening terminology and updating `GLOSSARY.md` and ADRs inline.
- **[software-factory](./skills/user-invoked/plan/software-factory/SKILL.md)**: Shared language for designing a software factory: the tasks it runs and the services it plugs into. Call it alongside a grilling session. User-invoked.

### implement

- **[gh-implement](./skills/user-invoked/implement/gh-implement/SKILL.md)**: Build the work described by a spec or set of tickets, driving `/gh-tdd` at pre-agreed seams and closing out with `/gh-code-review` before committing.
- **[gh-orchestrate](./skills/user-invoked/implement/gh-orchestrate/SKILL.md)**: Implement a whole spec on one integration branch. Works the tickets as a task graph, running implementer subagents across the ready frontier for maximum concurrency, then closes out with `/gh-code-review`.
- **[gh-triage](./skills/user-invoked/implement/gh-triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[orchestrate-n-save](./skills/user-invoked/implement/orchestrate-n-save/SKILL.md)**: Delegate the work to fresh subagents and remember what it taught you in a dated wiki, so the next session picks up the thread. User-invoked.
- **[save-n-run](./skills/user-invoked/implement/save-n-run/SKILL.md)**: Hand the current conversation off to a fresh background agent that picks up the work immediately, seeded with a handoff summary via `claude --bg`. User-invoked.

### write

- **[write-in-fragments](./skills/user-invoked/write/write-in-fragments/SKILL.md)**: Grilling session that mines you for fragments (heterogeneous nuggets of writing) and appends them to a single document as raw material for a future article.
- **[write-in-sequence](./skills/user-invoked/write/write-in-sequence/SKILL.md)**: Shape an article as a journey of beats, choose-your-own-adventure style. Pick a starting beat, write only that beat, then pivot to the next, until the article reaches a natural end.
- **[write-in-shape](./skills/user-invoked/write/write-in-shape/SKILL.md)**: Take a markdown file of raw material and shape it into an article paragraph by paragraph, arguing format choices at each step.

### setup

- **[setup-skills](./skills/user-invoked/setup/setup-skills/SKILL.md)**: Configure this repo for the engineering skills (issue tracker, triage labels, domain doc layout). Run once per repo.
- **[setup-ts-deep-modules](./skills/user-invoked/setup/setup-ts-deep-modules/SKILL.md)**: Wire dependency-cruiser into a TypeScript repo so each package is a deep module: implementation hidden in subfolders, reachable only through its entry-point files, tests exercising it through those. User-invoked.

## Agent-invoked

### design

- **[gh-code-design](./skills/agent-invoked/design/gh-code-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: small interfaces, clean seams, testable through the interface.
- **[gh-prototype](./skills/agent-invoked/design/gh-prototype/SKILL.md)**: Build a throwaway prototype to answer a design question: a single shareable HTML file for state/logic, or several toggleable UI variations.
- **[groom-plan](./skills/agent-invoked/design/groom-plan/SKILL.md)**: Interview the user relentlessly about a plan, decision, or idea until every branch of the design tree is resolved.

### code

- **[gh-code-review](./skills/agent-invoked/code/gh-code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/spec?), run as parallel sub-agents.
- **[gh-deep-dive](./skills/agent-invoked/code/gh-deep-dive/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug → minimise → hypothesise → instrument → fix → regression-test.
- **[gh-describe-change](./skills/agent-invoked/code/gh-describe-change/SKILL.md)**: The shape a pull request body should take: a summary as the smallest visual that makes the change clear, before/after evidence that it works, and a merge-danger call (one-way or two-way door, plus blast radius).
- **[gh-domain-modeling](./skills/agent-invoked/code/gh-domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model by challenging terms, stress-testing with scenarios, and updating `GLOSSARY.md` and ADRs inline.
- **[perfect-docs](./skills/agent-invoked/code/perfect-docs/SKILL.md)**: The target state for a library's docs site: quick starts, Learn, Guides and Reference, one home per fact, concepts in learning-graph order, every code example checked against the source, every export covered, rigorous cross-links and redirects.

### test

- **[gh-tdd](./skills/agent-invoked/test/gh-tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.

### research

- **[gh-research](./skills/agent-invoked/research/gh-research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo, run as a background agent.

### write

- **[create-manual-workflow](./skills/agent-invoked/write/create-manual-workflow/SKILL.md)**: Generate an interactive bash wizard that walks a human through steps only they can perform: provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover.
- **[write-for-agents](./skills/agent-invoked/write/write-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.

### setup

- **[gh-guardrails-cc](./skills/agent-invoked/setup/gh-guardrails-cc/SKILL.md)**: Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, etc.) before they execute.
- **[gh-setup-pre-commit](./skills/agent-invoked/setup/gh-setup-pre-commit/SKILL.md)**: Set up Husky pre-commit hooks with lint-staged, Prettier, type checking, and tests.
- **[migrate-to-shoehorn](./skills/agent-invoked/setup/migrate-to-shoehorn/SKILL.md)**: Migrate test files from `as` type assertions to @total-typescript/shoehorn.
- **[scaffold-exercises](./skills/agent-invoked/setup/scaffold-exercises/SKILL.md)**: Create exercise directory structures with sections, problems, solutions, and explainers.
