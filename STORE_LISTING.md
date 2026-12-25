# CarvusMotion — Google Play Store Listing & Release Checklist

## App Name
**CarvusMotion**

## Developer / Creator
**Aadil Fazal**

## Short Description (≤ 80 chars)
Create videos, motion graphics, color grades, and Canva-style designs anywhere.

## Full Description
**CarvusMotion** is an independent all-in-one creative studio created by **Aadil Fazal** to help creators edit videos, design kinetic typography, balance color and audio, and produce polished content on phones, tablets, and Chromebooks.

### Built for Every Screen
- **Phone**: Compact touch-first timeline with a floating Material 3 pill bar and centered **Carvus Liquid Dock**.
- **Tablet**: Dedicated left navigation rail, expansive preview stage, and centered Liquid Dock built for landscape creativity.
- **Chrome OS & Large Screens**: Desktop-class 3-pane NLE workstation with workspace presets (`Essentials`, `Canva`, `Color`, `Smart`, `VFX`, `SFX`), docked inspector, and hardware keyboard shortcuts (`Space`, `J`/`K`/`L`, `S`, `Ctrl+Z`, `Ctrl+Shift+Z`).
- **Light & Dark Themes**: Adaptive Midnight Studio dark mode and crisp Soft Ivory light mode across every screen.

### Key Editing Features
- **Multi-Track Video Editor**: Trim, split, crop, resize, adjust speed, opacity, position, undo/redo, and manage video, image, text, and audio tracks with real-time preview.
- **Color Grading & Audio Balance Studio**: One-tap cinematic grades (`Neutral`, `Teal & Orange`, `Moody Film`, `Golden Hour`, `Arctic Cool`, `Cinema B&W`, `Cyber Neon`), fine-tuned White Balance (`Temperature`, `Tint`, `Saturation`), Tone controls (`Exposure`, `Contrast`, `Highlights`, `Shadows`), plus per-clip audio level (0–200%), mute, and fade in/out.
- **Canva-Style Design Studio**: Editable multi-layer templates, badges/stickers/glass panels, and curated brand color palettes directly inside the timeline.
- **Typography & Text Studio**: 36 bundled fonts, expressive text effects, and customizable entrance/exit/motion animations.
- **200-Sound SFX Vault**: Built-in categorized sound effects with high-volume live preview and instant timeline insertion.
- **Smart Creator Tools**: Quick access to Auto Subtitles, Beat Sync, Background Remover, Motion Tracking, Video Enhancer, and Easy Keyframe Animation workflows.
- **Carvus ID (On-Device + Optional Cloud Auth)**: Fast local on-device account creation and sign-in with salted PBKDF2-HMAC-SHA256 hashing and masked password inputs — no PC connection required. Includes offline editing mode out of the box.
- **Gemini Action Registry Ready**: Structured internal action registry for supported Android assistant integrations with clear device-capability status.

### Independent App Notice
CarvusMotion is an independent creative application developed by **Aadil Fazal** to empower video editors, students, and designers everywhere. Open-source component attributions are available inside the app under *Settings → Open-source licences*.

---

## Play Store Assets in This Folder
- **App Icon — Square (512×512 PNG)**: `app_icon_512x512.png`
- **App Icon — Circular (512×512 PNG)**: `app_icon_round_512x512.png`
- **APK (arm64-v8a release, unsigned)**: `apk/CarvusMotion-release-unsigned.apk`
- **AAB (arm64-v8a release, unsigned)**: `aab/CarvusMotion-release.aab`
- **4K Raw Screenshots** (`screenshots/`):
  - `phone/` — 6 screenshots (`2160×3840`)
  - `tablet/` — 6 screenshots (`3840×2160`)
  - `Chromebook/` — 7 screenshots (`3840×2160`)
- **4K Framed Retro Promo Screenshots** (`screenshots/framed/`):
  - `phone/` — 6 comic-retro phone-framed posters (`2160×3840`) with `"Made by Myself (Aadil Fazal)"` branding
  - `tablet/` — 6 retro tablet-framed posters (`3840×2160`)
  - `Chromebook/` — 7 retro laptop-framed posters (`3840×2160`)

---

## Final Release Signing Checklist (Before Google Play Upload)
The packaged `CarvusMotion-release.aab` and `CarvusMotion-release-unsigned.apk` are compiled with `-Pfilmcraft.unsigned=true` and `arm64-v8a` for fast verification. Before uploading to Google Play Console:

1. **Generate or supply your upload keystore** and set environment variables / Gradle properties:
   - `FILMCRAFT_KEYSTORE` (path to `.jks` / `.keystore`)
   - `FILMCRAFT_KEYSTORE_PASSWORD`
   - `FILMCRAFT_KEY_ALIAS`
   - `FILMCRAFT_KEY_PASSWORD`
2. **Build signed multi-ABI AAB** (omit `-Pfilmcraft.unsigned=true` and `-Pfilmcraft.abis=arm64-v8a` to include `armeabi-v7a` + `x86_64` + `arm64-v8a` if needed):
   ```powershell
   .\gradlew.bat :app:bundleRelease --no-daemon --no-configuration-cache
   ```
3. **Optional cloud auth server**: If deploying a hosted HTTPS Carvus ID server, pass `-PcarvusApiUrl=https://your-domain.com`. Otherwise, release builds automatically use the self-contained on-device `LocalCarvusAuthEngine`.
4. **Play Console declarations**: Privacy policy URL, Data Safety form (offline-first local editing / local encrypted account DB), and Content Rating questionnaire.

---

## Honest Current Scope vs. Future Roadmap
Implemented and verified in this release:
- Adaptive Phone / Tablet / Chrome OS UI shells & Light/Dark themes
- Centered Carvus Liquid Dock & keyboard shortcuts
- Multi-track editor, Color Grading & Audio Balance Studio (`ColorGradingPanel`)
- Canva-style Templates, Stickers & Brand Kit panel
- Text Studio with 36 bundled fonts & effects/animations
- 200-sound SFX Vault
- Standalone on-device Carvus ID authentication (masked password fields)
- Internal Action Registry & capability detection for future Android 16+ AppFunctions rollouts

Planned future phases (not claimed as completed yet):
- Full 3D PBR scene renderer (Filament/Vulkan) & node-based compositing graph
- Sandboxed custom expression editor & full optical-flow interpolation
- Live Google Play-approved Gemini system-assistant binding once platform access is enabled
