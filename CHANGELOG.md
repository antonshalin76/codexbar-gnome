# Changelog

## 0.1.4 - 2026-12-20

- Replaced the Antigravity Gemini 4 Argon weekly slot with the Google AI Ultra monthly allowance used by external harnesses such as Pi.
- Show quota reset times in 24-hour local time (`HH:MM`).
- Find `pi` from the nvm default alias when the GNOME session PATH does not include it, and run it with that Node directory first on PATH, so the external monthly quota still renders.

## 0.1.3 - 2026-11-10

- Added Antigravity polling controls and quota display for Gemini Flash/Pro, Claude/GPT, and the separate Gemini 4 Argon weekly limit.
- Included measured Argon quota in the top-bar summary and omitted unmeasured windows instead of showing false zero values.
- Tracked StatusNotifierWatcher availability over D-Bus so panel recovery clears the startup warning without clearing other errors.
- Fixed GNOME and systemd autostart commands, including home directories containing spaces and special characters.
- Added regression coverage for watcher recovery, quota-group projection, and native systemd autostart generation.
- Preserved mounted or unknown temporary runtime trees during quality-gate cleanup.

## 0.1.2 - 2026-09-05

- Normalized quota-reset timestamps for Codex, Grok, Claude, and Claude/Z.AI in one local-time Codex-style format.
- Preserved provider reset descriptions only when no authoritative timestamp is available.
- Added deterministic coverage for timezone offsets, local date boundaries, DST, malformed timestamps, and every displayed quota slot.

## 0.1.1 - 2026-09-04

- Made GitHub release verification robust when asset digests are temporarily or permanently unavailable.
- Kept post-release verification bound to the immutable release commit while allowing repository development to continue.
- Updated GitHub Actions to maintained Node 24 releases and isolated generated release evidence from test fixtures.

## 0.1.0 - 2026-09-04

- Stabilized Codex, Grok, and Claude/Z.AI quota polling with bounded process execution.
- Added atomic settings persistence, concurrent refresh coordination, and native GTK details.
- Added transactional installation, ownership-safe removal, deterministic release archives, and CI gates.
- Added deterministic unit, integration, lifecycle, packaging, and X11 end-to-end coverage.
