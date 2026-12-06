# User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

## chat

- **[ask-someone](./chat/ask-someone/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for the one person who can (filled in async, or together over a meeting).
- **[compact-n-save](./chat/compact-n-save/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[create-guide](./chat/create-guide/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[gh-analyse-session](./chat/gh-analyse-session/SKILL.md)**: Suggest improvements to the coding agent's environment (navigation, automated checks, coding standards, steering files, tooling) after a session, most severe first.
- **[tell-me](./chat/tell-me/SKILL.md)**: Ask which skill or flow fits your situation. A router over the user-invoked skills in this repo.
- **[what-what](./chat/what-what/SKILL.md)**: Fire this the moment a message doesn't land. The agent re-pitches it with the context you're missing, in plain English, using your `GLOSSARY.md` vocabulary.

## plan

- **[brainstorm](./plan/brainstorm/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved.
- **[create-spec](./plan/create-spec/SKILL.md)**: Turn the current conversation into a spec and publish it to the issue tracker.
- **[create-tasks](./plan/create-tasks/SKILL.md)**: Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges, whether as text in a local file or as native blocking links on a real tracker.
- **[create-workflow-spec](./plan/create-workflow-spec/SKILL.md)**: Grill yourself into implementable workflow specs over multiple sessions, using the current directory as a stateful workspace. User-invoked.
- **[disambiguate](./plan/disambiguate/SKILL.md)**: Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on the issue tracker, resolved one at a time until the way to the destination is clear.
- **[gh-refactor](./plan/gh-refactor/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[gh-sharpen-design](./plan/gh-sharpen-design/SKILL.md)**: Grilling session that also builds your project's domain model, sharpening terminology and updating `GLOSSARY.md` and ADRs inline.
- **[software-factory](./plan/software-factory/SKILL.md)**: Shared language for designing a software factory: the tasks it runs and the services it plugs into. Call it alongside a grilling session. User-invoked.

## implement

- **[gh-implement](./implement/gh-implement/SKILL.md)**: Build the work described by a spec or set of tickets, driving `/gh-tdd` at pre-agreed seams and closing out with `/gh-code-review` before committing.
- **[gh-orchestrate](./implement/gh-orchestrate/SKILL.md)**: Implement a whole spec on one integration branch. Works the tickets as a task graph, running implementer subagents across the ready frontier for maximum concurrency, then closes out with `/gh-code-review`.
- **[gh-triage](./implement/gh-triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[orchestrate-n-save](./implement/orchestrate-n-save/SKILL.md)**: Delegate the work to fresh subagents and remember what it taught you in a dated wiki, so the next session picks up the thread. User-invoked.
- **[save-n-run](./implement/save-n-run/SKILL.md)**: Hand the current conversation off to a fresh background agent that picks up the work immediately, seeded with a handoff summary via `claude --bg`. User-invoked.

## write

- **[write-in-fragments](./write/write-in-fragments/SKILL.md)**: Grilling session that mines you for fragments (heterogeneous nuggets of writing) and appends them to a single document as raw material for a future article.
- **[write-in-sequence](./write/write-in-sequence/SKILL.md)**: Shape an article as a journey of beats, choose-your-own-adventure style. Pick a starting beat, write only that beat, then pivot to the next, until the article reaches a natural end.
- **[write-in-shape](./write/write-in-shape/SKILL.md)**: Take a markdown file of raw material and shape it into an article paragraph by paragraph, arguing format choices at each step.

## setup

- **[setup-skills](./setup/setup-skills/SKILL.md)**: Configure this repo for the engineering skills (issue tracker, triage labels, domain doc layout). Run once per repo.
- **[setup-ts-deep-modules](./setup/setup-ts-deep-modules/SKILL.md)**: Wire dependency-cruiser into a TypeScript repo so each package is a deep module: implementation hidden in subfolders, reachable only through its entry-point files, tests exercising it through those. User-invoked.
