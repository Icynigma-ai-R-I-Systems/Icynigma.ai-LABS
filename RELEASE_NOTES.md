# Icynigma.ai v1.2.4 Release Notes

**Release Date:** December 20, 2026  
**GitHub Pages URL:** [https://icynigma.github.io/Icynigma.ai-LABS/](https://icynigma.github.io/Icynigma.ai-LABS/) *(served directly from GitHub Pages via `web-app/dist` with `base: "./"`, custom `CNAME` removed)*  
**Platforms:** Android (`versionName = "1.2.0"`, `versionCode 4`, `minSdk 24`; export schema `appVersion = "1.2.4"`) & Web Workspace (`web-app/` `2.1.0`; export schema `appVersion = "1.2.4"`)

---

## What's New in v1.2.4

- **Cross-Platform Visual Workflow Automation Builder (Android + Web):** Added a pan/zoom node canvas with draggable nodes, bezier port wiring, live AI Router + MCP connector execution, `True`/`False` condition branching, local persistence with secret-redacted JSON export/import, and TalkBack / ARIA accessibility with a synced Accessible Outline mode.
- **GitHub Pages Domain Rollback (`CNAME` Removed):** Removed root `CNAME` and `web-app/public/CNAME` (`icynigma.co.za`) so `https://icynigma.github.io/Icynigma.ai-LABS/` serves directly without custom-domain redirect loops.
- **Workspace JSON Export & Custom Crew Personas (`v1.2.3` Included):** Full workspace export (`WorkspaceExport.kt` / `workspaceExport.ts`) with `[REDACTED]` secret stripping, custom persona builder (`CustomCrewPersona`), and granular audio/SFX + TTS volume controls.
- **Firebase AI Logic & App Check Verified:** Confirmed `configureAppCheck(this, intent)`, `Firebase.ai(backend = GenerativeBackend.googleAI())`, and zero hardcoded API keys.

---

## Verified Release Artifacts (Local Build)

| Artifact | Path | Size | SHA-256 |
| --- | --- | --- | --- |
| **Android Mobile APK (debug-signed universal)** | `.build-outputs/Icynigma.ai-v1.2.4-mobile.apk` | `32,645,842` bytes (~31.1 MiB) | `ce8fd2fa3ecdb2443e85df5062a9497da27d96490e3e5b6acb5093284aee7412` |
| **Standalone Single-File HTML** | `.build-outputs/icynigma-standalone-index.html` | `729,069` bytes (~712 KB) | `3fe562390b754e3c2b6bbb47cf0cc3238004b2df6299b5a4bca4e79099facc3f` |
| **Web `public_html` Bundle** | `.build-outputs/icynigma-web-public_html-v1.2.4.zip` | `190,040` bytes (~186 KB) | `2d0fa1cb5aeafb4e5188fc90f9b4b7408141eecddb1fbc95d48e098d6650067d` |

---

## Publish to GitHub Pages & GitHub Releases

1. In GitHub **Settings → Pages → Build and deployment → Source**, choose **GitHub Actions** and clear the **Custom domain** box so GitHub serves directly at `https://icynigma.github.io/Icynigma.ai-LABS/`.
2. Push `main` and tags from an authenticated machine:
   ```bash
   bash scripts/push_to_github.sh https://github.com/Icynigma/Icynigma.ai-LABS.git
   ```
3. You can also redirect your external domain (`icynigma.co.za`) at your DNS/registrar panel to `https://icynigma.github.io/Icynigma.ai-LABS/` once Pages is serving directly.
