# Agent-invoked

The agent can reach for these on its own when a task fits, and you can also type them.

## design

- **[gh-code-design](./design/gh-code-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: small interfaces, clean seams, testable through the interface.
- **[gh-prototype](./design/gh-prototype/SKILL.md)**: Build a throwaway prototype to answer a design question: a single shareable HTML file for state/logic, or several toggleable UI variations.
- **[groom-plan](./design/groom-plan/SKILL.md)**: Interview the user relentlessly about a plan, decision, or idea until every branch of the design tree is resolved.

## code

- **[gh-code-review](./code/gh-code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/spec?), run as parallel sub-agents.
- **[gh-deep-dive](./code/gh-deep-dive/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: build a feedback loop that goes red on this bug → minimise → hypothesise → instrument → fix → regression-test.
- **[gh-describe-change](./code/gh-describe-change/SKILL.md)**: The shape a pull request body should take: a summary as the smallest visual that makes the change clear, before/after evidence that it works, and a merge-danger call (one-way or two-way door, plus blast radius).
- **[gh-domain-modeling](./code/gh-domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model by challenging terms, stress-testing with scenarios, and updating `GLOSSARY.md` and ADRs inline.
- **[perfect-docs](./code/perfect-docs/SKILL.md)**: The target state for a library's docs site: quick starts, Learn, Guides and Reference, one home per fact, concepts in learning-graph order, every code example checked against the source, every export covered, rigorous cross-links and redirects.

## test

- **[gh-tdd](./test/gh-tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.

## research

- **[gh-research](./research/gh-research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo, run as a background agent.

## write

- **[create-manual-workflow](./write/create-manual-workflow/SKILL.md)**: Generate an interactive bash wizard that walks a human through steps only they can perform: provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover.
- **[write-for-agents](./write/write-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.

## setup

- **[gh-guardrails-cc](./setup/gh-guardrails-cc/SKILL.md)**: Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, etc.) before they execute.
- **[gh-setup-pre-commit](./setup/gh-setup-pre-commit/SKILL.md)**: Set up Husky pre-commit hooks with lint-staged, Prettier, type checking, and tests.
- **[migrate-to-shoehorn](./setup/migrate-to-shoehorn/SKILL.md)**: Migrate test files from `as` type assertions to @total-typescript/shoehorn.
- **[scaffold-exercises](./setup/scaffold-exercises/SKILL.md)**: Create exercise directory structures with sections, problems, solutions, and explainers.
