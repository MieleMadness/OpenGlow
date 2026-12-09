# OpenGlow — project parking record

**Status: ON HOLD (December 9, 2026).** Storage constraints. Resume only when Philip explicitly approves and confirms available storage. No target date. Do not clone, download dependencies, install, compile, start development or trigger builds while paused.

## Mission
A local-first universal RGB controller, initially for Windows, replacing SignalRGB without required accounts, subscriptions, cloud or telemetry.

## Starting point
Existing repository contains [Lumen](https://github.com/rahmidaniel/Lumen), whose README identifies MIT licensing and a bundled OpenRGB engine. Proposed architecture: Lumen's Tauri/Rust/React interface and separate OpenRGB hardware engine, subject to source audit. Retain upstream attribution and verify licensing, dependency notices, OpenRGB GPL obligations, updater endpoints and release provenance before distribution.

## Restart checklist
- [ ] Confirm free disk space and development/build storage location.
- [ ] Audit source, licenses, upstream sync, CI, security and updater behavior.
- [ ] Inventory actual RGB hardware and safely test compatibility without competing RGB controllers running.
- [ ] Establish Open-Photo-style versioning, changelog, local testing and batched CI practices.
- [ ] Establish OpenGlow branding, documentation and phased issue backlog.

## Future phases (not started)
1. **Core RGB:** discovery, device/LED control, basic effects, profiles, brightness, tray, startup, diagnostics. Acceptance: reliably replace everyday SignalRGB use on owner's hardware.
2. **Effects studio:** visual desk layout, layered effects, palettes, audio and screen-reactive lighting, import/export.
3. **Automation:** app/game profiles, schedules, WLED/Home Assistant, secure local API, optional MCP.
4. **Optional PC management:** monitoring, fans/cooling and LCDs; require independent safety validation and fail-safe behavior before cooling control is enabled.
5. **Optional local AI:** Ollama-generated validated lighting configurations without continuous model execution.

## References for future evaluation
- [OpenRGB](https://openrgb.org/) — hardware engine.
- [Lightloom](https://github.com/MrMoraleDev/Lightloom) — effect compatibility.
- [UnifiedRGB](https://github.com/fikal/UnifiedRGB) — cooling and monitoring.
- [Aurora](https://github.com/Aurora-RGB/Aurora) — gaming integrations.
- Artemis — inspiration only due to noncommercial license. Verify redistribution rights for all third-party effects and plugins.

No implementation is authorized by this roadmap. Existing upstream source and README are preserved. GitHub Issues was disabled when this record was created; enable it and create the backlog only when appropriate.
