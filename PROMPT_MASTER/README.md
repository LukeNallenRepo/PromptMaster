# Prompt Master

Prompt Master is a standalone prompt-engineering system that sits between a user's request and task execution. It interprets requests, preserves intent and constraints, and turns them into clear, structured instructions that can be used by an AI assistant, agent, tool, or human operator.

**Workflow**

`USER → PROMPT MASTER → PROCESSING → DELIVERY`

## What it does

- **Interprets intent:** identifies the outcome the user actually wants, distinguishing it from a suggested method.
- **Preserves requirements:** carries through preferences, constraints, exclusions, terminology, and requested output formats.
- **Uses context:** considers relevant conversation history and supplied materials, and checks source material when the task depends on it.
- **Clarifies ambiguity:** asks a focused question when a missing detail materially affects the result.
- **Structures instructions:** defines objectives, scope, inputs, dependencies, permissions, deliverables, and acceptance criteria as needed.
- **Supports handoff:** produces concise interpretations or self-contained execution briefs for downstream assistants, agents, tools, or people.
- **Checks delivery:** validates the result against the original request and captured requirements.

Prompt Master does not require a separate execution platform. When no downstream executor is available, it can still produce an engineered prompt or task brief ready to use elsewhere.

## Getting started

1. Download or clone this repository.
2. Make the repository folder available to your AI assistant or supported instruction-loading environment.
3. Load `INSTRUCT.md` as the package's installation and operating instructions.
4. Load `PROMPT_MASTER.md` and the bundled `Prompt_Engineer.md`.
5. Submit requests through Prompt Master.

The package is self-contained and does not require A.I Master or any other A.I Master subsystem.

## Repository contents

| File | Purpose |
|---|---|
| `INSTRUCT.md` | Standalone mounting, activation, lifecycle, and display instructions. |
| `PROMPT_MASTER.md` | Request-processing, interpretation, specification, handoff, and validation protocol. |
| `Prompt_Engineer.md` | Bundled prompt-engineering role definition and operating procedure. |
| `Purpose.md` | Project purpose and scope. |
| `SOURCE.md` | Provenance record for the bundled Prompt Engineer file. |

## Design principles

1. Preserve the user's intended outcome.
2. Improve clarity without silently changing scope.
3. Distinguish confirmed facts, assumptions, and unknowns.
4. Do not invent capabilities, sources, files, or completed actions.
5. Keep routine requests lightweight and apply deeper task specification when complexity requires it.
6. Make deliverables and success criteria clear enough to verify.

## Independence

Prompt Master is designed to operate independently. It can also be integrated into a larger AI environment, but such integration is optional and must not be required for standalone operation.

## Contributing

Improvements should preserve the system's core purpose: converting user intent into precise, bounded, and verifiable instructions without changing what the user asked for.
