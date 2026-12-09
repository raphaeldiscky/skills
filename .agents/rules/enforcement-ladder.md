# Enforcement ladder: a check before a rule

**When something must always hold, make a check enforce it. Write a rule, a skill or a review note only for what
no check can decide.** A check fails the same way every time, for every agent and every person. A rule is context:
an agent reads it, weighs it, and can decide it doesn't apply.

Work down the list and use the first layer that can hold the requirement at a cost that fits. The layers stack;
a later one never replaces an earlier one.

1. **Shape: make the right thing the easy thing.** Types that make illegal states unrepresentable; input parsed
   at the edge and trusted after that; database constraints (NOT NULL, CHECK, UNIQUE, foreign keys); code
   generated from one source of truth (schema to types, OpenAPI to clients); deep modules with clear boundaries.
   Repo-wide changes go through codemods that edit the syntax tree (`ast-grep`, LSP rename), not find-and-replace.
   Agents copy what they see, so propose deleting dead code and legacy APIs.
2. **Static analysis:** type checking, formatters, lint rules, Opengrep rules for project patterns and security,
   import-boundary and dependency rules, and unused-code and unused-export detection. Keep false positives rare:
   a check people learn to ignore is worse than none.
3. **Tests:** integration tests through the public surface by default; narrow unit and property-based tests for
   pure logic, never mock-heavy tests that restate the code; a few end-to-end tests for critical journeys, since
   larger tests are slower and flakier. Golden files, fuzzing, model-based, differential and contract tests where
   the code calls for them, and mutation testing to check the tests would catch a bug.
4. **Formal methods,** only for named protocols where orderings and crashes decide correctness: model checking
   (TLA+, Quint), SMT solvers (Z3), proof assistants (Lean, Rocq), design by contract. A model checker proves the
   model, not the code, so replay its traces against the code.
5. **Runtime, alongside every layer above,** because only it sees real traffic: assertions and invariants,
   deterministic simulation, record and replay, tracing and observability, feature flags and canary releases.
6. **Agent guardrails:** hooks, deny rules, sandboxes and managed settings, for what an agent must or must not do
   every time.
7. **Judgment:** rules, skills, prompts and code review, for what nothing above can decide.

Every layer runs in a fast feedback loop: CI gates, hermetic and reproducible builds, sandboxed environments, fast
tests, and evals for behavior that depends on a model. A check that runs only nightly doesn't guide an agent.

- When a mistake repeats, or before writing a new rule, propose the earliest check that would stop it and what
  it costs.
- A new tool, lint plugin or CI gate is a dependency: propose it and ask first.
- When a check takes over a rule, shrink the rule to a pointer to the check, or delete it.
- When only judgment can decide, a rule is the right place. Say why no check can.
