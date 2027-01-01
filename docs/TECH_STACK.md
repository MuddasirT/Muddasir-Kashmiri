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

## Validation required
Record host architecture, Android Studio version, Android SDK/emulator versions, AOSP branch/tag and manifest revision, JDK/Gradle/Kotlin versions, build host and virtualization setup, and model/runtime version with measured memory and latency.

AOSP host build support and resource requirements must be checked against the chosen release. A dedicated Linux x86-64 build host may be necessary.
