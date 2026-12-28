# 2026 Architectural Roadmap

## Phase 0: Stabilize the repository

**Goal:** make the repository navigable and distinguish verified behavior from proposals.

- retain 2024 and 2025 material in versioned archive directories;
- canonicalize the README and remove stale paths;
- document which framework is recommended for general, CLI, XML, and agent use;
- add a prompt and document inventory with model, platform, status, and compatibility fields;
- link external demonstrations only where they remain available.

**Exit criterion:** all README paths resolve, and every current entry point has an explicit status.

## Phase 1: Create a compatibility and evaluation layer

**Goal:** determine whether framework changes improve output rather than only changing format.

- define a small canonical fixture set for ambiguity, coding, research, and high-stakes analysis;
- score instruction adherence, factual grounding, calibration, verbosity, and false certainty;
- test each core framework in at least two relevant host environments;
- publish only verified platform behavior;
- keep prompt-only claims separate from runtime capabilities.

**Exit criterion:** baseline results exist for the canonical frameworks and a regression check is reproducible.

## Phase 2: Separate the methodology from host-specific skills

**Goal:** reduce duplication and make extensions composable.

- define a core interaction contract independent of model vendor;
- split host adapters from domain lenses;
- define context fields for intent, constraints, evidence, decisions, and unresolved questions;
- make optional tools and MCP dependencies explicit;
- keep every variant traceable to the core contract.

**Exit criterion:** a core framework plus host adapter plus domain lens can be assembled without maintaining duplicate text.

## Phase 3: Add structured context and evidence

**Goal:** advance from prompt-level context claims to inspectable context management.

- add a schema for session state and evidence provenance;
- retain decisions and preferences only with an explicit persistence boundary;
- separate retrieved facts from model inference;
- support redaction or user-controlled export;
- expose context-health and stale-context warnings.

**Exit criterion:** context can be inspected, corrected, exported, and removed by the user.

## Phase 4: Add agent and tool workflows

**Goal:** apply the original calibration intent to agentic execution.

- require a plan for multi-step or tool-using work;
- separate plan approval from execution in high-impact workflows;
- record tool calls and evidence alongside the final answer;
- provide stop conditions and failure recovery;
- support specialist modes as lenses rather than oversized all-purpose prompts.

**Exit criterion:** agent workflows are auditable and preserve the user's intent across tool and context boundaries.

## Prioritized implementation plan

| Priority | Change | Reason |
| --- | --- | --- |
| P0 | Repair and clarify README navigation | Removes broken onboarding and establishes one verified entry point |
| P0 | Preserve and label historical material | Retains provenance without presenting obsolete behavior as current |
| P1 | Add framework inventory and compatibility metadata | Makes variants comparable and discoverable |
| P1 | Add evaluation fixtures and rubric | Prevents format changes from masquerading as quality improvements |
| P2 | Extract core, adapter, and lens contracts | Addresses drift and duplication across variants |
| P2 | Add inspectable context state | Advances feedback and continuity beyond prompt text |
| P3 | Add agent telemetry and tool audit records | Provides evidence for agentic deployment and debugging |

## Initial design constraints

- Prompt-only behavior must not be presented as installed software behavior.
- The framework should remain model-agnostic unless a variant documents host requirements.
- Human-visible reasoning should be configurable rather than mandatory in every interface.
- Personalization should require clear user consent and offer removal.
- Evaluation should test correctness and calibration, not merely output length or formatting.
- Archives are preserved for history and are not candidate canonical implementations.
