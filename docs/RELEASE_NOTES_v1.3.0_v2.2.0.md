# Icynigma.ai release notes

## Android 1.3.0 · Web 2.2.0

### Model options and routing

- Added GitHub Models and Hugging Face Inference model choices for online use. Configure a GitHub personal access token or Hugging Face token in Settings; provider free tiers, model availability, and quotas apply.
- Added Dolphin GGUF and Qwen GGUF repository entries to the Android local-model catalog, with source links.
- Ollama remains optional for the web app. If a configured local Ollama endpoint is unavailable, online provider routing can continue when internet and provider credentials are available.
- GGUF catalog entries provide downloadable weights; they do not add an embedded Android inference engine. Running downloaded weights offline still requires a compatible local Ollama or llama.cpp server.

### Assistant identity

- Enforced the iEnigma AI identity in shared system instructions, crew modes, and custom-persona prompts across Android and web.

### Verification

- Web: `npm --prefix web-app run lint`, `npm --prefix web-app test`, and `npm --prefix web-app run build`.
- Android: catalog and identity unit coverage is included in the app test suite; build/test execution requires the Android Gradle Plugin and SDK repositories to be reachable.
