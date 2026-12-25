# Openspec Coverage Report: iarmbus

Generated: 2026-12-25 by openspec-coverage (second run, after spec improvements)

## Total Score: 83 / 100 (previous run: 52.4)

| Category | Weight | Previous | Now |
| --- | --- | --- | --- |
| Code to Spec Coverage | 40 | 26.4 | 40.0 |
| Architecture HLA Specification | 10 | 5.0 | 9.0 |
| Performance Specification | 10 | 0.0 | 3.0 |
| External Interface Specification | 10 | 8.0 | 9.0 |
| Security Specification | 10 | 5.0 | 8.0 |
| Versioning & Compatibility Specification | 10 | 1.0 | 5.0 |
| Conformance Testing Automation and Validation | 10 | 7.0 | 9.0 |
| **Total** | **100** | **52.4** | **83.0** |

Code to Spec Coverage is computed from the code. The other six categories are judged by hand from the spec and repository.

## Scope and Method

- Specs found: `openspec/specs/iarmbus/spec.md` (the only spec; 34 requirements, passes `openspec validate --specs --strict`).
- Code scanned: every C function definition in `core/*.c` and `template/*.c` (140 unique functions). Header declarations, macros, and types are not counted as methods. Test code under `test/` and `unit_tests/` is excluded from scoring.
- `// Spec: <name>` comments: none in the code. Coverage comes only from the spec's `## Covered Code` section.
- Declared-vs-actual check: every function listed under `## Covered Code` for a scanned file exists in that file.

## What Changed Since the Last Run

1. **Orphaned D-Bus code now has requirements.** Behavior that previously had no requirement is now specified: unique bus names, signal-name validity, daemon unavailability, malformed message tolerance, RPC reply validation, diagnostic logging, dispatch thread naming, library context access, PID file writing, and daemon heartbeat and command line. The orphaned helpers (`log`, `IARM_Bus_RegisterForLog`, `IARM_Bus_WritePIDFile`, `_EventHandler_FuncWrapper`, `_Is_Context_*`, `dispatchThread*`, `IARM_GetContext`, `Dump*`, `_dump*`, `logCallback`) are mapped to them.
2. **Legacy backend and template mapped.** The non-D-Bus sources and `template/` are now listed in Covered Code as implementations of the same API, and the architecture component table says they are not built. This is an Open Query, not a settled decision.
3. **Architecture / Design** section added: diagram, component-to-code table, and design notes.
4. **External Interfaces** expanded: per-function inputs, outputs, and errors, data types, a usage example.
5. **Security** now has a threat table, with each mitigation linked to a test, and the residual risks.
6. **Versioning & Compatibility**, **Performance**, and **Conformance** sections filled with what the repository supports, including a requirement-to-test traceability table.

## Code to Spec Coverage (40 / 40)

| Sub-criterion | Weight | Result | Score |
| --- | --- | --- | --- |
| Reference Coverage | 20 | 140 / 140 methods = 100% | 20.0 |
| Spec Existence | 10 | 1 / 1 referenced specs exist = 100% | 10.0 |
| Spec Completeness | 5 | 1 / 1 specs have Overview, Description, Requirements = 100% | 5.0 |
| No Orphaned Code | 5 | 140 / 140 = 100% | 5.0 |

| File | Built into binaries | Methods | Covered | Orphaned |
| --- | --- | --- | --- | --- |
| core/libIBus-dbus.c | yes | 36 | 36 | 0 |
| core/libIARM-dbus.c | yes | 20 | 20 | 0 |
| core/libIBusDaemon-dbus.c | yes | 19 | 19 | 0 |
| core/IARMDaemonMain-dbus.c | yes | 4 | 4 | 0 |
| core/libIBus.c | no (legacy) | 23 | 23 | 0 |
| core/libIARM.c | no (legacy) | 17 | 17 | 0 |
| core/libIBusDaemon.c | no (legacy) | 11 | 11 | 0 |
| core/IARMDaemonMain.c | no (legacy) | 4 | 4 | 0 |
| template/barMgr.c | no (template) | 5 | 5 | 0 |
| template/barMgrMain.c | no (template) | 1 | 1 | 0 |
| **Total** | | **140** | **140** | **0** |

Of the 76 methods that were orphaned before, 15 were in the built D-Bus sources and 61 were in the legacy backend and template. Coverage of only the built D-Bus sources is now 79 / 79.

Caveat: listing a function under Covered Code counts as coverage for scoring, but it is not proof that the code was checked against a requirement. The 61 legacy and template methods have not been checked against the requirements (see Open Queries in the spec). Without them, the Reference Coverage score would still be 79 / 140 = 56%, so this part of the score depends on the decision about legacy code.

## Architecture HLA Specification (9 / 10)

| Sub-criterion | Score | Notes |
| --- | --- | --- |
| Presence of HLA spec | 3 / 3 | Architecture / Design section with design notes. |
| Clarity of diagrams | 2 / 3 | One Mermaid flowchart. No sequence or state diagram in the spec; those remain in README.md. |
| Component/module mapping | 2 / 2 | Component table with responsibility and code per row. |
| Traceability to code | 2 / 2 | Table rows name files, and Covered Code lists every function. |

## Performance Specification (3 / 10)

| Sub-criterion | Score | Notes |
| --- | --- | --- |
| Presence | 2 / 3 | Section lists the timing and resource characteristics the code fixes, but sets no targets. |
| Defined metrics | 1 / 3 | Only implementation constants (timeouts, poll interval, heartbeat, name size). No latency, throughput, or memory targets. |
| Test coverage | 0 / 2 | No performance tests. |
| Results & validation | 0 / 2 | None. |

Reaching a higher score needs targets from the project owner. I did not invent any.

## External Interface Specification (9 / 10)

| Sub-criterion | Score | Notes |
| --- | --- | --- |
| Presence | 3 / 3 | Dedicated section. |
| Inputs/outputs/types | 3 / 3 | Per-function inputs, outputs, and errors; enumerations and parameter structures. |
| Documentation completeness | 1 / 2 | The daemon-internal request structures (such as the ownership request) are not described, and `IARM_Bus_GetContext` is declared but not implemented in the D-Bus backend. |
| Validation/examples | 2 / 2 | Inline usage example plus `sampleApp.c`, `test_event_client.c`, `test_event_daemon.c`, and the L1 tests. |

## Security Specification (8 / 10)

| Sub-criterion | Score | Notes |
| --- | --- | --- |
| Presence | 3 / 3 | Dedicated section with trust boundary. |
| Threat model/analysis | 2 / 3 | Threat table with mitigations and verification. It is not a full threat model: no attacker capabilities or data-flow analysis. |
| Security requirements | 1 / 2 | Input-validation requirements exist. There are none for caller authorization, because the code has no such mechanism. |
| Validation/testing | 2 / 2 | Shell checks and L1 tests are linked to each mitigation. |

Residual risks recorded in the spec: the daemon trusts the requester name inside the request, and no authorization model exists.

## Versioning & Compatibility Specification (5 / 10)

| Sub-criterion | Score | Notes |
| --- | --- | --- |
| Presence | 3 / 3 | Section with content. |
| Versioning scheme | 1 / 3 | `X.Y.Z` tags and CHANGELOG are documented, but `configure.ac` (1.0) does not match the latest release (1.1.1). |
| Backward/forward compatibility | 1 / 2 | Wire and structure-size coupling are described. No stated guarantee between releases. |
| Migration/upgrade path | 0 / 2 | None exists. Stated as "deployed together". |

## Conformance Testing Automation and Validation (9 / 10)

| Sub-criterion | Score | Notes |
| --- | --- | --- |
| Presence | 3 / 3 | L1 tests, shell checks, and the `L1-tests.yml` workflow. |
| Test coverage | 3 / 3 | Traceability table maps 33 of 34 requirements to tests. Dispatch thread naming has no test. |
| Test documentation | 2 / 2 | Spec explains how to run and read results. |
| Validation results | 1 / 2 | The five shell checks passed in this run. The L1 suite was not run here because cmake is not installed; its results are in the CI artifacts only. |

## Missing / Mismatched Specs

- No code references a spec that does not exist.
- `conf/iarmbusd.service` is listed in Covered Code. It has no functions, so it is not counted.
- Open items in the spec (not blocking the score): legacy backend scope, `IARM_Bus_GetContext` declared but not implemented, `IARM_BUS_EVENT_RESOLUTIONCHANGE` never published, the disabled method-call dispatch thread, and the `IARM_Bus_Init` documented-versus-actual error code.

## Orphaned Code

None among the scanned source files. Test code is not scored: `test/*.c` and `unit_tests/L1Tests/**` define 41 functions that no spec references.

## Remaining Improvements

1. **Performance (3 / 10):** needs targets from the project, for example RPC round-trip latency and event delivery latency, plus a test that checks them. Worth up to 7 points.
2. **Versioning (5 / 10):** align `configure.ac` with the release tags, and state a compatibility policy and upgrade path. Worth up to 5 points.
3. **Legacy code decision:** retire the non-D-Bus backend and template, or verify them against the requirements. This protects 61 methods of coverage from being nominal.
4. **Security (8 / 10):** decide on sender verification and authorization for daemon methods; then add requirements and tests. Worth up to 2 points.
5. **L1 results (9 / 10):** record L1 results in the spec or a tracked file. Worth about 1 point.
6. **Dispatch thread naming:** add a test, which would close the last gap in traceability.
