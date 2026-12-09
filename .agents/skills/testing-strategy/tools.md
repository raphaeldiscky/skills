# Tools by language

Use what the project already has first. A new tool is a dependency, so propose it before adding it. The names
below were checked in November 2026. Confirm the current version and API in each tool's docs before relying on a
flag.

| Strategy | Go | Python | TypeScript / JS | Rust | Java / Kotlin |
| --- | --- | --- | --- | --- | --- |
| Real database in a container | testcontainers-go | testcontainers-python | testcontainers (node) | testcontainers | Testcontainers |
| Property-based | rapid (`pgregory.net/rapid`) | Hypothesis | fast-check | proptest | jqwik |
| Stateful / model-based | rapid `T.Repeat` | Hypothesis `RuleBasedStateMachine` | fast-check `fc.commands` + `modelRun` / `asyncModelRun` | proptest-state-machine | jqwik `ActionChain` |
| Fuzzing | `go test -fuzz` (built in) | Atheris | Jazzer.js (open-source maintenance stopped; check its status) | cargo-fuzz | Jazzer |
| Golden / snapshot | gotest.tools `golden`, goldie | syrupy | Vitest / Jest snapshots, `toMatchFileSnapshot` | insta | ApprovalTests.Java |
| Mutation | gremlins (check diff support in your version) | mutmut, Cosmic Ray | StrykerJS | cargo-mutants (`--in-diff`) | PIT (pitest) |
| Consumer-driven contracts | pact-go | pact-python | pact-js | pact_consumer (pact-rust) | pact-jvm |
| Deterministic simulation | no standard library: in-process services with a controlled broker and clock, or Antithesis | — | — | turmoil, madsim | — |

These tools don't depend on the code's language:

| Need | Tool |
| --- | --- |
| OpenAPI conformance from the spec | Schemathesis (property-based, built on Hypothesis). Dredd is archived |
| Breaking-change diff of an OpenAPI spec | oasdiff |
| Formal spec + traces | Quint (writes ITF), TLA+ with TLC or Apalache (Apalache writes ITF), P |
| Reading ITF traces | itf-go (Go); quint-connect (Rust, with TypeScript and Elixir ports); or a small JSON decoder |
| Black-box fault injection on a cluster | Jepsen |

## Mobile apps

For an iOS and Android app, and a Kotlin Multiplatform one in particular. Checked in December 2026.

| Strategy | Kotlin Multiplatform (shared code) | Android | iOS |
| --- | --- | --- | --- |
| Unit tests | kotlin-test and kotlinx-coroutines-test in `commonTest`, run on every target | the shared tests on the JVM host; JUnit for app code | the shared tests on the simulator; XCTest or Swift Testing for Swift code |
| Property-based | kotest-property, on every target | the shared properties | the shared properties |
| Golden / snapshot | none shared: renderers differ, so each platform keeps its own goldens | Roborazzi on Robolectric, no emulator | swift-snapshot-testing |
| Device conformance (case catalog) | the cases in a test-support module | instrumented tests drive the platform adapters | an XCTest harness calls the shared runner |
| UI flows | Maestro: one YAML flow for both platforms, matched on shared test ids | Compose UI test or Espresso, in process | XCUITest, in process |

Keep test ids and copy in shared code, and fail a literal id with a lint rule, so the two apps can't drift apart.
