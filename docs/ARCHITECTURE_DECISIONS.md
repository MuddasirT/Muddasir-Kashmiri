# Architecture Decision Log

Record confirmed decisions here. Proposals belong in architecture documents until accepted.

## ADR-001: Mobile is the first product target
- **Date:** 2027-01-01
- **Status:** Accepted
- **Decision:** Develop Muddasir-Kashmiri Mobile before Desktop.
- **Rationale:** The user selected the mobile edition as the first target.
- **Consequence:** Prioritize mobile architecture, emulator build, UI, Android app compatibility and AI integration.

## ADR-002: Android Emulator is the first execution target
- **Date:** 2027-01-01
- **Status:** Accepted
- **Decision:** Run and validate the first mobile OS prototype in an Android Emulator.
- **Rationale:** The user explicitly specified emulator-first development.
- **Consequence:** Do not make physical-device flashing the initial milestone. Establish a bootable emulator image first.

## ADR-003: GitHub is canonical project memory
- **Date:** 2027-01-01
- **Status:** Accepted
- **Decision:** Preserve meaningful project context from chats in this repository, including requirements, decisions, architecture, research, implementation progress, test evidence, blockers and next steps.
- **Rationale:** The user explicitly requested project context from conversations be remembered on GitHub.
- **Consequence:** Update PROJECT_MEMORY.md and relevant docs after meaningful sessions. Append to docs/CHAT_CONTEXT_LOG.md. Never commit secrets or credentials.

## ADR-004: AOSP is the leading mobile foundation
- **Date:** 2027-01-01
- **Status:** Proposed, pending technical validation
- **Decision under consideration:** Use AOSP as the mobile OS foundation.
- **Rationale:** It offers an Android platform foundation and a route to native Android application compatibility.
- **Validation needed:** Choose AOSP release, verify build host requirements and emulator support, and confirm integration approach.


## ADR-005: The primary deliverable is an operating system, not a standalone app
- **Date:** 2027-01-01
- **Status:** Accepted
- **Decision:** Muddasir-Kashmiri Mobile is developed as an OS project whose first major deliverable is a customized, bootable system image. A launcher is a component of the OS, not the project itself.
- **Rationale:** The user explicitly clarified that the project is an operating system, not an Android application project.
- **Consequence:** Prioritize AOSP/platform source, build infrastructure, system integration and boot validation. Do not substitute a standalone Android app/Gradle scaffold for OS development. Any system app work must be framed as a component of the OS architecture.
