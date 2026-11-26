# Optional Resource-Level Subtitle Scheduler

`LocaleRuntime/Classes/LocalePlayer.uc` subclasses the original `AesSedai` player class and delegates default behavior while scheduling locale-configured subtitle cues for a single sound event.

This is an opt-in prototype, not a DLL hook or a default replacement. Build/rollback instructions and known compatibility limits are documented in [SUBTITLE_SEGMENTS.md](../../docs/SUBTITLE_SEGMENTS.md). No compiled packages or original game assets are committed here.
