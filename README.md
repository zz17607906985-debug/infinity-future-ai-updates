# ∞未来 AI desktop updates

This public repository serves signed Windows installer updates for ∞未来 AI. The application source code is maintained in a separate private repository and is not published here.

Each stable release must include exactly one versioned installer (`FutureAI-Setup-<version>-x64.exe`) and the matching `update-manifest.json`. The desktop client verifies the Ed25519 signature, installer byte count, and SHA-256 digest before offering an update. Releases must use the `v<version>` tag format.

Do not upload source archives, signing private keys, user data, or unrelated build artifacts. Update signing keys are kept outside this repository.

The feed is not ready for client updates until a complete signed release is published.