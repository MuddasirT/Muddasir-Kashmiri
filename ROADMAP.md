# Muddasir-Kashmiri Mobile Roadmap

_Last updated: 2027-01-01_

| Phase | Goal | Status |
|---|---|---|
| 0 | Product definition, project memory and architecture baseline | In progress |
| 1 | Development environment and AOSP/emulator feasibility | In progress |
| 2 | Reproducible customized AOSP emulator image | Not started |
| 3 | Original system UI, launcher and core experience | Not started |
| 4 | Android application installation and compatibility validation | Not started |
| 5 | AI assistant, local inference and permissioned tools | Not started |
| 6 | Security, reliability, performance and update strategy | Not started |
| 7 | Physical-device feasibility and supported-device work | Deferred |
| 8 | Cross-device services and Desktop edition | Future |

## Phase 0: Baseline
Define requirements, architecture proposals, decisions and working agreements. Keep confirmed decisions separate from open choices.

## Phase 1: Environment and feasibility
Confirmed: the user's Android Emulator is already installed and working. Android Studio, Android SDK and ADB are already available on the MacBook M4.

Open infrastructure requirement: no Linux x86-64 AOSP build machine is currently available. Current official AOSP build requirements specify x86-64 Linux, at least 64 GB RAM and at least 400 GB free disk. The Mac remains the development workstation for Android app/launcher work. A temporary cloud x86-64 Linux VM is a candidate for AOSP builds, but no provider or VM has been selected or provisioned.

A Google Cloud E2 standard VM with 16 vCPUs and 64 GB RAM is one possible x86 VM shape to evaluate; persistent disk is separate. Verify actual region availability, disk performance and full cost before provisioning. Do not select ARM-based instances for the documented x86-64 AOSP build host.

**Exit criterion:** documented, repeatable development environment plan, including a cost-approved supported Linux build host or a clearly scoped alternative.

## Phase 2: Bootable emulator image
Obtain and build the selected AOSP release using a supported host. Make a minimal traceable customization, boot it in Android Emulator, and capture exact commands, versions, logs and evidence.

**Exit criterion:** customized system image boots reliably in the emulator.

## Phase 3: System experience
Define visual language; implement launcher/home experience; integrate navigation, settings entry points and essential UX; validate lifecycle, display sizes, accessibility and stability.

## Phase 4: Android app compatibility
Install and launch representative APKs. Validate permissions, notifications, background execution and storage. Maintain a compatibility test matrix and document limitations.

## Phase 5: AI platform
Define trust boundaries; integrate local inference; add voice and natural-language interaction; add constrained tools, user-controlled memory, audit history and optional cloud inference.

## Phase 6: Hardening
Threat-model privileged components and AI tool execution. Apply least privilege, sandboxing and resource limits. Test update/recovery paths, crashes, performance and privacy. Establish automated regression checks.

## Phase 7: Physical-device feasibility
Only after emulator milestones are stable, select a target device and verify bootloader policy, kernel sources, device tree, vendor components and hardware support. Do not promise compatibility before device-specific verification.

## Phase 8: Wider ecosystem
Desktop and cross-device capabilities remain long-term goals and are not prerequisites for the initial mobile prototype.


### Phase 3 preparation: Compose launcher scaffold

A starter Android application has been added under `mobile/` on branch `feature/mobile-compose-launcher`. It contains a static Compose home-screen concept and is intended for the user-confirmed `Medium_Phone` AVD.

**Status:** Source scaffold created; build and emulator validation not yet performed.

**Next exit checks:** Android Studio Gradle sync succeeds, app compiles, app installs and launches on `Medium_Phone`, and a baseline screenshot is captured. This remains an app-level prototype, not an AOSP-integrated launcher or OS image.


## Scope clarification (2027-01-01)
This is an **OS project**, not a standalone Android app project. The target deliverable remains a customized, bootable Muddasir-Kashmiri Mobile system image. The launcher and other Compose-based system UI may be developed as OS components later, but they do not replace the AOSP/platform build.

No standalone Android Gradle app scaffold is retained in the repository. Before adding source, define the AOSP source/build layout, selected release/target and Linux build-host workflow. The next milestone is a reproducible OS build environment and minimal bootable customized image, not an independently installed app.
