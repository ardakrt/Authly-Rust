# Changelog

## 1.0.2

- Eliminate excessive WebView2 GPU usage by removing nested `backdrop-filter: blur(...)` layers from repeating account cards, pills, and overlays.
- Replace continuous 60/144 FPS `countdown-shrink` animations and per-card timers with a single shared 1-second tick in `HomePage` that pauses when the window is hidden.

## 1.0.1

- Enforce single-instance execution (`tauri-plugin-single-instance`) and focus/restore the existing or tray-minimized Authly window instead of launching a second instance.
- Clear active copied TOTP codes from the clipboard immediately on lock or tray quit, zeroize sensitive Rust request structs on drop, require lock checks on `parse_otp_auth_uri`, clamp `autoLockTimeout`, and restrict Unix vault directory/database permissions (`0o700`/`0o600`).
- Remediate dependency advisories (`react-router-dom` `7.18.7`, `cross-spawn` `7.1.2`, `minimatch` `11.0.12`, and `cookie` `0.18.3`).

## 1.0.0

- Migrate the desktop application backend to Tauri v2 (Rust) and configure `ardakrt/Authly-Rust` releases and update checks.
- Eliminate the startup black screen by deferring window reveal until the UI is painted and serving bundled local fonts offline.
- Harden security: remove `localStorage` fallback storage, replace shell spawning in smoke tests, enforce strict CSP and trusted GitHub release URL checks, zeroize sensitive Rust secret/PIN buffers, and clear the cached vault master key on lock.

## 0.3.12

- Fix account search dialog (`SearchDialog`) to load registered accounts and live TOTP codes instead of showing an empty-accounts message.
- Filter and rank accounts across issuer and account name with Turkish and default locale case matching, keyboard navigation (`ArrowUp`/`ArrowDown`/`Enter`/`Escape`), one-click TOTP code copy, and jump-to-card highlighting.
- Refresh TOTP codes on period rollover while the search dialog is open and reset search state when closed or locked.

## 0.3.11

- Validate and normalize Base32 account keys before storage; isolate unreadable legacy accounts so healthy codes remain available.
- Reject malformed migration QR data and unsupported HOTP accounts; save selected QR accounts atomically.
- Reload accounts after PIN unlock and clear sensitive views when the application locks.
- Enforce inactivity locking in main, lock on system lock/suspend, and revoke pending sensitive operations across lock sessions.
- Restore grouped accounts and backups atomically; continue reading legacy backups and report missing group metadata without skipping accounts.
- Add regression coverage and real Electron account/lock/unlock smoke checks.
