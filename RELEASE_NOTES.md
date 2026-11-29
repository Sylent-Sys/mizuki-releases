# Mizuki v2026.11.17 (Stable)

Released: 2026-11-29 | Build: 26112916

## Added
- **Redesigned Settings Experience:** Rebuilt Settings with a responsive two-pane sidebar layout on desktop and a clean drill-down category list on mobile, organized into Personal (Account & Sync, Appearance, Playback) and System (Storage & Downloads, Network, App & Updates, About) groups with live summaries.
- **Instant Settings Search:** Added cross-category search inside Settings to jump straight to any preference, automatically expanding Advanced Network Options when searching for connection limits or Usenet (NNTP) settings.
- **Network Unsaved Changes Bar:** Editing speed limits, custom encrypted DNS URLs, or advanced network fields now displays a dedicated Save / Cancel bar so changes are never applied accidentally and unsaved drafts stay intact while toggling switches.

## Changed & Improved
- **Clearer Everyday Labels Across Settings & Extensions:** Replaced technical wording with plain-English labels across Settings, Extensions, and PRO licensing, tightened mobile segmented controls so all DNS provider names stay readable without clipping, and refined accent button contrast across all four built-in themes (Blackout, Whiteout, Catppuccin, and Dracula).
- **Progressive Advanced Network Options:** Connection limits, live tracker peer refresh, and optional Usenet (NNTP) server settings now stay neatly tucked inside an expandable Advanced Network Options panel until needed.
- **Platform-Aware Settings:** Desktop-only controls (such as Minimize to System Tray and Open Logs Folder) now appear only on desktop platforms, keeping mobile Settings streamlined.

## Fixed
- **Android Back Button Navigation in Settings:** Fixed an issue where pressing the Android hardware Back button inside a Settings sub-page exited the app instead of returning to the Settings category list.
- **Tonal Button & Accent Styling:** Fixed theme accent container colors across all four built-in palettes so tonal buttons and badges render with crisp contrast.
- **Settings Resize & Input Validation:** Fixed resizing between desktop and mobile layouts hiding active search results, ensured numeric network inputs accept digits only, and preserved unsaved edits if saving fails.

---

## Downloads & SHA-256 Checksums

### Windows (64-bit)
- **Installer:** [Mizuki-Setup-2026.11.17.exe](https://github.com/Sylent-Sys/mizuki-releases/releases/download/v2026.11.17/Mizuki-Setup-2026.11.17.exe) (~33.3 MB)
  - `sha256: 76daa4df8d4c472d92fd3a48e1a345abda4f078d8f1d0a78198d1bf269814d1e`
  - Unversioned alias: `Mizuki-Setup-x64.exe` (`sha256: 76daa4df8d4c472d92fd3a48e1a345abda4f078d8f1d0a78198d1bf269814d1e`)
- **Portable Archive:** [Mizuki-Windows-x64-2026.11.17.zip](https://github.com/Sylent-Sys/mizuki-releases/releases/download/v2026.11.17/Mizuki-Windows-x64-2026.11.17.zip) (~45.6 MB)
  - `sha256: a572b1bfaf98658cf527ce5b2908a18764effb14a520b9a86771c1312742981e`

### Android (Split per ABI / Android 10+)
- **arm64-v8a:** [Mizuki-Android-arm64-v8a-2026.11.17.apk](https://github.com/Sylent-Sys/mizuki-releases/releases/download/v2026.11.17/Mizuki-Android-arm64-v8a-2026.11.17.apk) (~53.2 MB)
  - `sha256: 3bb24924e7b64623954d4a4846b417b2883adc7075fee024541abeb1442f073e`
- **armeabi-v7a:** [Mizuki-Android-armeabi-v7a-2026.11.17.apk](https://github.com/Sylent-Sys/mizuki-releases/releases/download/v2026.11.17/Mizuki-Android-armeabi-v7a-2026.11.17.apk) (~46.1 MB)
  - `sha256: 6c70a063d81f2427a343ef483946db835bcd9e7ca6780867fb4f2860f55cc9ee`
- **x86_64:** [Mizuki-Android-x86_64-2026.11.17.apk](https://github.com/Sylent-Sys/mizuki-releases/releases/download/v2026.11.17/Mizuki-Android-x86_64-2026.11.17.apk) (~59.3 MB)
  - `sha256: 9cae54b8d91970bb67fc0715b77897d91e040763fbb3bcb9bf129a15480725ff`

---

### Legal & Compliance Notice
Mizuki is a free-to-use, neutral media player and BitTorrent client. It does not host, provide, index, or distribute any copyrighted media content or torrent metadata out of the box. Users are solely responsible for the content they choose to stream or download.
