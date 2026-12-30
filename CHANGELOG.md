# Changelog

All notable user-facing changes to **PhiTone · φ** (by [riqaa.xyz](https://riqaa.xyz)) are documented in this file.

## [2.4.0] - 2026-12-30

### Added
- **Built-in User Guide (`?`) & About (`ⓘ`) dialog** across Web, Windows 10/11, and Android in all 11 languages — includes step-by-step usage cards, shortcuts, version `2.4.0`, developer credit (**[riqaa.xyz](https://riqaa.xyz)**), and personal/commercial Freeware license terms.
- **Unified brand name:** Renamed to **PhiTone · φ** across all 11 languages and platforms, keeping the signature golden-spiral color-wheel emblem.
- **Self-contained Windows 10 / 11 (x64) desktop app** (`PhiTone.exe`) — runs without installing .NET 8 separately, with dark title bar (including pre-20H1 Windows 10 fallback), Snap Layouts support, crisp HiDPI rendering, persistent local profile, webcam/clipboard permissions, and localized WebView2 Runtime prompt.
- **Signed Android release APK** (`PhiTone-Android-v2.4.0.apk`, `Android 7.0+`) for seamless future updates.
- **One-click camera close** across all 11 languages: overlay `✕` button + `LIVE` badge on camera preview, red `✕ Close camera` button, always-visible pulsing top active-camera pill, `Esc` shortcut on Windows, and hardware Back button support on Android — immediately stops and releases the camera stream.

### Changed
- Reduced supported UI languages to 11 (`English`, `Русский`, `Deutsch`, `Français`, `Español`, `Português`, `Türkçe`, `中文`, `日本語`, `한국어`, `العربية`).

## [2.3.0] - 2026-12-29

### Added
- Automatic OS locale detection across languages (including full `RTL` layout for Arabic) and native-language text inside all Live Preview scenes.
- Native Android app with dark edge-to-edge system bars, runtime camera permission, native photo picker, file save & share support, and hardware Back button integration.
- Ergonomic touch polish (improved sliders/buttons on touchscreens, subtle haptic feedback, compact floating wheel HUD on phones).

## [2.2.0] - 2026-12-29

### Changed
- Replaced bottom swatch grid with a **unified full-width top palette ribbon** featuring equal vs `φ` width toggle, inline copy confirmation, lock/anchor actions, WCAG contrast readouts, and compact mobile active-swatch bar.
- Reorganized Spiral Controls into 3 compact groups (*Geometry*, *Spiral*, *Lightness*) with gold-filled slider tracks and `Space` randomization shortcut.

## [2.1.0] - 2026-12-29

### Changed
- Redesigned responsive layout (3-column desktop, 2-column sticky tablet/laptop, sticky compact mobile wheel with 1-tap expand/collapse button `⤢`/`⤡`) so the color wheel and spiral controls stay visible together.

## [2.0.0] - 2026-12-29

### Added
- Perceptual `OKLCH`, painter's Itten `RYB`, and classic `HSL` color wheel modes.
- Single Golden Spiral, Double Spiral (`180°`), and Phyllotaxis (`137.5°`) modes with 3–8 swatches, 6 lightness moods, lockable slots, and exact anchor snapping.
- Interactive HiDPI canvas wheel with mouse/touch drag, draggable origin handle, and scroll/pinch curl control.
- 5 live preview scenes (*UI*, *Poster*, *Interior*, *Outfit*, *Pattern*) in golden-ratio proportions.
- Color matching presets, photo eyedropper with 5-color k-means extraction, live camera AR eyedropper, CVD simulation, WCAG 2.1 checks, PNG/SVG/CSS/Tailwind/GPL/ASE exports, shareable links, and local favorites.

## [1.0.0]

- Initial color wheel and golden spiral prototype.
