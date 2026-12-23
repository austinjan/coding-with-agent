# Project Bootstrap

- Project: [name and purpose]
- Users: [who needs it and why]
- First feature: [one user workflow and expected outcome]
- Stack: [optional, recommend if omitted]
- Constraints: [platform, deployment, compatibility, budget, etc.]

Build a working foundation that helps engineers and coding agents
find, understand, change, and verify behavior with minimal overhead.

## Phase 1 — Design only

Inspect the workspace and existing instructions in read-only mode.
Ask only about unknowns that materially affect the design.

Present a concise proposal in chat covering:

1. Recommended stack, key trade-offs, and hard-to-reverse decisions.
2. Directory map and the smallest useful set of modules.
3. Each module's decisions, data ownership, public contracts,
   and allowed and forbidden dependencies.
4. The first workflow, acceptance criteria, and proposed CI checks.
5. One likely future change. Identify affected files and explain
   which modules should remain untouched. Do not implement it.

**Stop and wait for my explicit approval of this proposal.**
Do not write files, install dependencies, scaffold, or commit.
If I request revisions, update the proposal and wait again.

## Phase 2 — Implement after approval

Preserve existing work. Make routine decisions independently.
Return for approval if the agreed architecture must materially change.

- Build the first workflow end to end as the reference example.
  Avoid speculative modules and infrastructure.
- Allow cross-module reading. Enforce dependencies through public
  interfaces and keep each business decision in one place.
- Document non-obvious exceptions beside the relevant code.
  Explain when and why they apply, and when they can be removed.
- Set up reproducible builds, dependency management, safe example
  configuration, and appropriate ignore rules. Never store secrets.
- Add focused behavior tests and an integration test for the workflow.
- Configure formatting, linting, type checks where applicable,
  and automated checks for the approved architecture boundaries.

### Verification

Provide one local verification command and run it in CI.
Include a permanent pair of isolated dependency fixtures.
The valid case must pass. The invalid case must trigger the intended
rule by name or diagnostic code. An unrelated failure must fail the test.

Keep fixtures separate from production code. Do not modify production
files to simulate violations, weaken checks, or rely on Git rollback.
Commit only if authorized.

### Documentation

- README.md — setup, run, build, and verification commands.
- ARCHITECTURE.md — ownership, contracts, dependencies, and rationale.
- AGENTS.md — fewer than 80 lines. Include only repository-specific
  commands, a directory map, and hard boundaries. Never copy this
  prompt or generic engineering advice into it.

### Delivery

Run verification. Report what works, exact commands and results,
any unverified CI or deployment steps, and remaining risks.
Update the future-change walkthrough using actual file paths.
