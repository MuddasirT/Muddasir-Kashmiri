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
| First test target | Android Emulator | Running, ADB verified |
| AVD name | `Medium_Phone` | User-confirmed configured AVD name |
| Emulator guest OS | Android 17, API 37 | User-provided ADB output |
| Emulator guest ABI | arm64-v8a | User-provided ADB output |
| Emulator product/device | sdk_gphone16k_arm64 / emu64a16k | User-provided ADB output |
| Emulator build fingerprint | google/sdk_gphone16k_arm64/emu64a16k:17/CP31.260623.012/16064790:user/dev-keys | User-provided ADB output |
| Build system | AOSP build tools; Gradle for Android modules | Workflow to be established |

## Verified emulator connection

ADB reports one connected device: `emulator-5554`, state `device`, transport ID `1`. The guest reports Android 17 (API 37), ABI `arm64-v8a`, model/product `sdk_gphone16k_arm64`, device `emu64a16k`. The build fingerprint is a Google emulator image fingerprint, not a Muddasir-Kashmiri custom image. The user later confirmed the configured AVD name is `Medium_Phone`. The shell could not resolve `emulator` by command name, but the executable exists under `~/Library/Android/sdk/emulator/emulator`; use its full path or add the SDK emulator and platform-tools directories to zsh PATH.

This is a confirmed test environment, not evidence of a successful AOSP build or custom system image.

## Developer machine

Known: MacBook M4, 24 GB RAM, approximately 540 GB SSD capacity, existing Ollama environment and Qwen3 model family for experimentation. Android Studio, Android SDK and ADB are already installed.

## AOSP build-host feasibility research (2027-01-01)

- Current official AOSP setup requirements specify a 64-bit x86 workstation, a 64-bit Linux distribution with glibc 2.17 or later, at least 400 GB free disk, and at least 64 GB RAM.
- Official AOSP documentation states that Android OS development on macOS has not been supported since Android 11 (June 22, 2021).
- The user's Apple Silicon MacBook M4 with 24 GB RAM and approximately 540 GB SSD therefore does not meet the documented host requirements for a current full AOSP build.
- Recommended path to validate: keep the Mac for Android Studio, app/launcher development and emulator-side work; use a separate supported Linux x86-64 build host for full AOSP source/build. Do not start a full checkout on the Mac based on unsupported assumptions.
- AOSP documentation also shows a Cuttlefish phone target example: `aosp_cf_x86_64_only_phone-aosp_current-userdebug`. Confirm the chosen branch and emulator workflow before adopting it.
- The currently working guest is ARM64, whereas the cited Cuttlefish example is x86-64. Do not assume the image architectures are interchangeable. Choose the target deliberately and test host/emulator compatibility.

Sources:
- https://source.android.com/docs/setup/start/requirements
- https://source.android.com/docs/setup/start
- https://source.android.com/docs/setup/build/building

## Validation required

Record host architecture, Android Studio version, Android SDK/emulator versions, AOSP branch/tag and manifest revision, JDK/Gradle/Kotlin versions, build host and virtualization setup, and model/runtime version with measured memory and latency.

AOSP host build support and resource requirements must be checked against the chosen release. A dedicated Linux x86-64 build host may be necessary.
