# Technology Stack

_Status: Candidate stack. Validate versions and compatibility before implementation._

| Area | Candidate | Status / notes |
|---|---|---|
| Mobile OS base | AOSP | Leading proposal; release not selected |
| Kernel/platform | Android/Linux kernel and Android framework | Inherited from selected AOSP base |
| UI | Kotlin + Jetpack Compose | Preferred for Android-facing UI |
| System services | Kotlin and/or Rust | Select per service and platform integration needs |
| AI orchestration | Python + FastAPI + LangGraph | Candidate for higher-level agent workflows |
| Local inference | llama.cpp or another Android-compatible runtime | Benchmark on emulator and target hardware |
| Local persistence | SQLite / Android platform storage | Select per component |
| First test target | Android Emulator | Confirmed |
| Build system | AOSP build tools; Gradle for Android modules | Workflow to be established |

## Developer machine

Known: MacBook M4, 24 GB RAM, approximately 540 GB SSD capacity, existing Ollama environment and Qwen3 model family for experimentation.

## AOSP build-host feasibility research (2027-01-01)

- Current official AOSP setup requirements specify a 64-bit x86 workstation, a 64-bit Linux distribution with glibc 2.17 or later, at least 400 GB free disk, and at least 64 GB RAM.
- Official AOSP documentation states that Android OS development on macOS has not been supported since Android 11 (June 22, 2021).
- The user's Apple Silicon MacBook M4 with 24 GB RAM and approximately 540 GB SSD therefore does not meet the documented host requirements for a current full AOSP build.
- Recommended path to validate: keep the Mac for Android Studio, app/launcher development and emulator-side work; use a separate supported Linux x86-64 build host for full AOSP source/build. Do not start a full checkout on the Mac based on unsupported assumptions.
- AOSP documentation also shows a Cuttlefish phone target example: `aosp_cf_x86_64_only_phone-aosp_current-userdebug`. Confirm the chosen branch and emulator workflow before adopting it.

Sources:
- https://source.android.com/docs/setup/start/requirements
- https://source.android.com/docs/setup/start
- https://source.android.com/docs/setup/build/building

## Validation required

Record host architecture, Android Studio version, Android SDK/emulator versions, AOSP branch/tag and manifest revision, JDK/Gradle/Kotlin versions, build host and virtualization setup, and model/runtime version with measured memory and latency.

AOSP host build support and resource requirements must be checked against the chosen release. A dedicated Linux x86-64 build host may be necessary.
