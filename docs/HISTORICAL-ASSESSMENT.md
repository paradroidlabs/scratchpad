# 2024 Vision and Current-State Assessment

## Historical specification

The original 2024 README described Scratchpad as a user-defined framework for a sophisticated assistant, focused on "user/machine calibration" and reasoning from context to conclusion. The earliest framework expressed this as a visible `<scratchpad>` working area that records key information, hypotheses, user intent, reasoning steps, cognitive operations, metacognition, and output conclusions.

The historical design also anticipated:

- automatic activation in AI profiles or workspace prompts;
- dynamic adaptation to user context;
- visible or inspectable reasoning;
- theory-of-mind and perspective analysis;
- abstraction, comparison, inference, and synthesis;
- correction of errors and integration of feedback;
- multi-step reasoning across complex domains;
- platform-specific and purpose-built variants;
- extensibility through forks and custom frameworks.

## What evolved

The project expanded from the single 2024 template into a collection of more specific prompt families:

- general and refined frameworks;
- concise, XML, CLI, and profile-oriented variants;
- deep-research, app-design, writing, emotional-intelligence, and benchmark protocols;
- named personas and multi-turn workflow patterns;
- an agent skill package derived from the methodology.

The current collection retains the original calibration loop, but it has no shared executable runtime. Its behavior depends on the host model, system-prompt support, tool access, and the instructions in each variant.

## Implemented

- **Structured reasoning:** Active framework variants include attention, user intent, constraints, context, cognitive operations, reasoning pathways, and metacognition.
- **Visible calibration:** Core variants use explicit scratchpad or thinking blocks that may be shown to the user.
- **Modularity:** The repository separates core frameworks, purpose-built protocols, personas, alternate versions, and archives.
- **Context continuity:** Modern variants include context integration and latent or session context mechanisms.
- **Tool-aware workflows:** CLI and agent-oriented variants add operational planning and tool-use awareness.
- **Research and specialist modes:** Deep research and domain-specific protocols provide more complete task structures.

## Abandoned or superseded

- **Canvas as a stable repository feature:** The 2024 README relied on now-obsolete Perplexity Canvas and CPLX-era behavior. Canvas integration is documented as historical rather than a current dependency.
- **Automatic universal activation:** Modern host platforms vary in custom instruction and agent-skill support. Activation cannot be guaranteed across all environments.
- **A single canonical 2024 prompt:** The repository has evolved through multiple refinements and variants. `2.6` or `2.7` labels do not describe one consistently maintained implementation.
- **Learning from feedback as an implicit system capability:** Feedback integration is a prompt instruction, not a persistent learning or memory subsystem.

## Incomplete

- README navigation previously contained many stale or nonexistent paths.
- Historical and active files are not governed by a unified version or compatibility policy.
- The 2026 skill has unresolved or runtime-specific reference assumptions that should be validated in the target agent platform.
- No repository-wide test suite confirms that a framework still produces the expected sections or constraints.
- No standard evaluation dataset distinguishes useful reasoning guidance from output bloat.
- Context storage, provenance, and telemetry are described at the prompt level but are not shared implementation features.

## Contemporary opportunity

Agentic tools now make the original vision more achievable when implemented with clear boundaries:

- tools can replace unsupported claims with repository and web evidence;
- agents can maintain structured task state rather than carrying all context in free-text prompt blocks;
- durable artifacts can retain decisions, constraints, and evidence;
- evaluations can compare variants on factuality, calibration, verbosity, and instruction adherence;
- skill metadata can declare activation, tools, and platform dependencies;
- MCP or native tool interfaces can expose context and memory capabilities explicitly.

These capabilities should remain optional enhancements. The central interaction should continue to strengthen human judgment and retain human-readable provenance.
