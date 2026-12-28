# Scratchpad

Scratchpad is a repository of reasoning methodologies for calibrating human-AI collaboration. It originated in 2024 as a structured, visible reasoning framework for AI profiles and chat environments, with a focus on user intent, context, transparent logic, and iterative refinement.

The project is now best understood as a **prompt and methodology library**, not as a single installable application. Use it by selecting a framework for a specific model or workflow, reviewing the complete instructions, and adapting the structure to that environment.

## Start here

- For the most complete general framework, use [Scratchpad-Refined-2025.txt](Scratchpad-Refined-2025.txt).
- For a shorter prompt, use [scratchpad-concise-080725.txt](scratchpad-concise-080725.txt).
- For CLI and agent workflows, use [_scratchpad-CLI-103125.txt](_scratchpad-CLI-103125.txt).
- For XML-oriented platform integration, use [_scratchpad-XML-2025.txt](_scratchpad-XML-2025.txt).
- For the reusable agent skill, use [paradroid-scratchpad-skill](paradroid-scratchpad-skill).

## Framework categories

### Core frameworks

| Framework | Purpose |
| --- | --- |
| [Scratchpad-Refined-2025.txt](Scratchpad-Refined-2025.txt) | Structured, transparent reasoning with attention, calibration, alternative analysis, metacognition, and final checks |
| [scratchpad-concise-080725.txt](scratchpad-concise-080725.txt) | Compact deployment of the core interaction pattern |
| [_scratchpad-CLI-103125.txt](_scratchpad-CLI-103125.txt) | Development and command-line workflows |
| [_scratchpad-XML-2025.txt](_scratchpad-XML-2025.txt) | XML-formatted integration variant |
| [_scratchpad_emergent-110325.txt](_scratchpad_emergent-110325.txt) | Emergent behavior and extended context experiment |
| [_scratchpad_think_101825.txt](_scratchpad_think_101825.txt) | Expanded thinking and reasoning variant |

Additional retained variants are available in [alternate-active-versions](alternate-active-versions/) and in [\_archive-2024](_archive-2024/) and [\_archive-2025](_archive-2025/).

### Purpose-built protocols

- [Deep Researcher](purpose-built/_Deep_Researcher_Protocol.md) for long-form research, source analysis, and structured reporting.
- [G.A.B.G. App-Game Design](purpose-built/_G.A.B.G-Phased_App-Game_Design.md) for phased product and game planning.
- [Saganpad](purpose-built/_saganpad_072525.md) for scientific, skeptical, wonder-oriented reasoning.
- [Novelize AI](purpose-built/_Novelize_Creative-Writer-Protocol.md) for narrative and character planning.
- [Human Condition Benchmark](purpose-built/_Human%20Condition%20Benchmark.md) for comparative human-behavior analysis.
- [Unified Conscious Embodiment](purpose-built/Unified%20Conscious%20Embodiment.md) for integrated perspective-taking.
- [Integrated Emotional Intelligence](purpose-built/Integrated%20Emotional%20Intelligence%20Thinking%20Framework%20with%20Scientific%20Validation.md) for emotionally informed analysis.

Persona and workflow variants are in [assistant-workflows-tasks-personas](assistant-workflows-tasks-personas/).

## Deployment

Scratchpad is a set of plain-text and Markdown instructions. It does not require a package manager or runtime.

1. Choose a framework matching the model and task.
2. Add the framework to a system prompt, custom instruction, project instruction, or agent skill.
3. Keep a visible calibration or scratchpad block when the model and interface support it.
4. Use the framework's constraints consistently; do not combine long variants without testing.
5. Review outputs for unsupported claims, hidden assumptions, and context drift.

For agent environments, treat tools and repository context as separate from the reasoning prompt. The prompt may govern interaction, while tools provide verified operations and evidence.

## Principles

- **Calibration over command:** infer intent, surface assumptions, and confirm context before execution.
- **Transparency:** reasoning structure should be visible and inspectable unless the user explicitly requests otherwise.
- **Augmentation over automation:** strengthen judgment rather than create a dependency.
- **Format is function:** stable sections make context, constraints, and reasoning easier to audit.
- **Context sovereignty:** preserve the user's context and make important continuity explicit.
- **Evidence over confidence:** distinguish verified information, inference, and unknowns.

## Project status

The 2024 vision established the core reasoning and context-calibration pattern. It is implemented as reusable prompts and variants; it is not implemented as a product with a shared runtime or telemetry system.

The repository has evolved into a broad prompt collection, so format compatibility, duplication, and provenance vary. Historical, active, and experimental material are kept separately. See [the 2026 historical assessment](docs/HISTORICAL-ASSESSMENT.md) and [architectural roadmap](docs/ROADMAP.md).

### Verified vs. proposed

| Capability | Status |
| --- | --- |
| Visible structured scratchpad | Implemented in core framework variants |
| User intent and context calibration | Implemented as prompt instructions |
| Cognitive operations and reasoning pathways | Implemented in core framework variants |
| Platform-specific variants | Implemented across CLI, XML, PPLX, and persona protocols |
| Specialist deep-research workflows | Implemented as purpose-built prompt material |
| Reusable agent skill | Implemented as [paradroid-scratchpad-skill](paradroid-scratchpad-skill), with runtime-specific verification still required |
| Unified model-independent runtime | Not implemented |
| Automated context-state management | Proposed; no shared implementation |
| Telemetry and evaluation harness | Proposed; no verified repository-wide harness |
| Cross-variant compatibility tests | Proposed |

## Showcase

- [Four-image analysis](showcase/4%20images.png)
- [Scratchpad in action](showcase/scratchpad%20from%20main_new.gif)
- [Creating a collection](showcase/create%20scratchpad%20collection.gif)
- [TLDR task with Canvas](showcase/TLDR%20Task%20with%20Canvas.png)
- [White paper](showcase/white%20paper.md)

## Historical documentation

The original README and early framework are preserved for provenance:

- [Original 2024 README](_archive-2024/readme_2024.md) — historical specification
- [Original 2024 scratchpad prompt](_archive-2024/__scratchpad-think-ORIGINAL-2024.txt)
- [September 2024 core framework](_archive-2024/coreframework_sept2024.md)
- [2024 JSON framework](_archive-2024/JSON_core_framework.md)

## Contributing

1. Fork or branch from `main`.
2. Choose a category and preserve its existing convention.
3. For a framework change, state the intended model/platform and compatibility assumptions.
4. Keep experimental material out of the primary entry points unless it has been validated.
5. Update README and documentation links when paths change.
6. Open a pull request; do not merge modernization changes without review.

Framework contributions should include the prompt, a brief usage example, and known limitations or unsupported assumptions.

## License

Scratchpad is licensed under the MIT License. See [license.txt](license.txt).
