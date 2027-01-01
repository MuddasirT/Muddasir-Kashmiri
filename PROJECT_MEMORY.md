# Muddasir-Kashmiri Project Memory

_Last updated: 2027-01-01_

This is the canonical current-state handoff. Update it whenever a meaningful decision, milestone, test result, blocker or next step changes.

## Product identity
- Official name: **Muddasir-Kashmiri** (exact spelling and hyphenation).
- First edition: **Muddasir-Kashmiri Mobile**.
- Long-term ecosystem: Muddasir-Kashmiri Desktop.
- Vision: an AI-native OS ecosystem supporting multiple application ecosystems under one controlled AI platform.
- Vision phrase: **“One operating system. Three application ecosystems. One AI brain.”**
- Do not rename this project Andy OS. Other Andy projects are separate.

## Current priority
- Mobile is the first and only active product-development target.
- First runtime target: **Android Emulator**, confirmed connected and running.
- Android Studio, Android SDK and ADB are already available on the MacBook M4.
- Build, boot and test in the emulator before attempting physical-device installation.
- Do not flash a phone during the initial milestone.
- First major success criterion: boot a customized Muddasir-Kashmiri Mobile system image in an Android Emulator.
- A Compose launcher prototype can be an intermediate step, but a launcher alone is not the finished OS. The longer-term target is a customized AOSP-based system image.

## Established product requirements
- Run Android applications.
- Have its own system identity, launcher, home screen, navigation and settings.
- Integrate an intelligent assistant with natural-language and voice interaction.
- Support local AI inference and offline-capable experiences where practical.
- Allow optional cloud inference.
- Provide memory and automation with user approval and control.
- Enforce permission boundaries, sandboxing, resource limits and audit logs.
- Eventually connect with Muddasir-Kashmiri Desktop.

## Proposed mobile architecture
These are working proposals, not all final decisions:
- AOSP as the mobile OS foundation.
- Android/Linux kernel and Android framework.
- Kotlin and Jetpack Compose for Android-facing UI.
- Kotlin and/or Rust for privileged system services, selected per use case.
- Python, FastAPI and LangGraph for higher-level AI orchestration where appropriate.
- llama.cpp or another suitable runtime for local inference.
- SQLite / Android platform storage for local persistence.
- Explicitly permissioned system APIs for AI tool execution.

See [mobile architecture](docs/MOBILE_ARCHITECTURE.md), [technology stack](docs/TECH_STACK.md), and [architecture decisions](docs/ARCHITECTURE_DECISIONS.md).

## Developer environment context
Known environment:
- MacBook M4, 24 GB RAM, approximately 540 GB SSD capacity.
- Android Studio, Android SDK and ADB already installed.
- Android Emulator is running and visible to ADB as `emulator-5554`.
- Emulator product: `sdk_gphone16k_arm64`; model: `sdk_gphone16k_arm64`; device: `emu64a16k`.
- Guest OS reports Android 17, API level 37.
- Guest ABI: `arm64-v8a`.
- Build fingerprint: `google/sdk_gphone16k_arm64/emu64a16k:17/CP31.260623.012/16064790:user/dev-keys`.
- This identifies the current Google Android Emulator image. It is not a Muddasir-Kashmiri build and does not establish that an AOSP image has been compiled.
- The AVD name was not included in the pasted output; retrieve it with `emulator -list-avds` if needed.
- Existing Ollama setup and local Qwen3 models are candidates for experimentation.
- No Linux x86-64 AOSP build machine is currently available.

### AOSP host feasibility (researched 2027-01-01)
- Current official AOSP build requirements specify 64-bit x86 Linux, at least 400 GB free disk and at least 64 GB RAM.
- Official documentation says macOS has not been supported for Android OS development since Android 11.
- The MacBook M4 is therefore not a supported host for a current full AOSP build under the published requirements.
- Working direction: use the Mac for Android Studio, app/launcher development and emulator client work; evaluate a temporary cloud Linux x86-64 build host for full AOSP builds.
- Google Cloud E2 standard VM types include an x86 option with 16 vCPUs and 64 GB RAM; storage is separately billed. This is a candidate only, not a selected or provisioned machine. Verify region, price and disk configuration before use. Avoid ARM VM types for the documented x86-64 AOSP build host.
- References: https://source.android.com/docs/setup/start/requirements, https://source.android.com/docs/setup/start, https://docs.cloud.google.com/compute/docs/general-purpose-machines

## Current implementation status
**Planning / architecture and environment verification only.** Not yet verified or implemented:
- AOSP source checkout or build.
- Customized Android Emulator system image.
- Custom launcher integrated into the system image.
- AI assistant integrated into system services.
- Android app compatibility test suite.
- Physical-device image or deployment.

## Project memory protocol
GitHub is the canonical durable project memory. Chat conversations are working sessions; meaningful project context from those sessions must be captured here.

For every meaningful project discussion, preserve:
- requirements and constraints;
- confirmed decisions and rationale;
- proposals that remain unconfirmed;
- architecture and technology changes;
- research findings with source links and dates;
- implementation changes and commit references;
- test commands, environment, results and limitations;
- blockers, risks, unresolved questions and next actions.

Append a dated entry to [CHAT_CONTEXT_LOG.md](docs/CHAT_CONTEXT_LOG.md) after meaningful chat-derived discussions. Update the relevant living documents as the current state changes.

### Accuracy and safety rules
- Label items Decision, Proposal, Implemented, Tested or Open question as appropriate.
- Never describe planned work as implemented.
- Never claim a test/build succeeded without evidence.
- Preserve historical decisions rather than silently rewriting them.
- Never store passwords, API keys, tokens, private credentials or other secrets in GitHub.
- Capture project-relevant context, not indiscriminate personal data.
- When uncertain whether a detail is final, record it as a proposal or open question.

## Immediate next actions
1. Use the confirmed `Medium_Phone` AVD for launcher UI work; inspect installed emulator packages/system image metadata if needed.
2. Start the Android-side launcher/system-experience prototype on the Mac.
3. Evaluate a temporary x86-64 Linux cloud build host with at least 64 GB RAM and 400 GB free disk; do not provision until cost is reviewed and approved.
4. Decide whether to build an ARM64 Cuttlefish target matching the current guest architecture or use a supported x86-64 Cuttlefish target. Confirm the chosen branch and host/emulator workflow before committing to either.
5. Select and sync a specific AOSP release/manifest on the build host.
6. Build a minimal customized emulator image and boot it in the existing Android Emulator or a compatible Cuttlefish workflow.
7. Record versions, commands, logs and verification evidence here.
