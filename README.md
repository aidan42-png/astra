# Astra AI

Standalone Android AI app project. The native Android source archive is currently being prepared for this repository.

## Planned model setup
- Local default: Qwen3.5-9B GGUF Q4_K_M, reasoning enabled by default.
- Optional local alternative: Qwen3.5-9B Obliterated GGUF Q4_K_M.
- Claude, GPT, and Gemini 3.1 Pro are displayed as unconnected online options; real provider authentication and routing are not implemented yet.

## Build status
The Android GitHub Actions workflow is configured to extract `AstraAI-native-source-v0.3.0.zip`, fetch the pinned llama.cpp source, and attempt an arm64 debug APK build. A successful compile is not the same as device validation; the 9B model still needs memory and performance testing on a physical Android device.
