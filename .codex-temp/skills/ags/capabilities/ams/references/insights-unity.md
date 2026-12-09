---
last-verified: 2026-11-27
see-also:
- '[insights.md](insights.md)'
- '[insights-unreal.md](insights-unreal.md)'
- '[insights-capture-setup.md](../insights-capture-setup.md)'
---

# AMS Insights on Unity

Read this when a capture or server image reports `engine: "unity"`, or when the user says their dedicated server is
built with Unity.

## What works today

| Part | State |
|---|---|
| Capture setup | **Works.** `capture-guidance` accepts `engine: "unity"` and returns the Unity CaptureSDK's flags and notes. Quote them as returned |
| Capture analysis | **Not yet.** A Unity capture is stored, but its analysis ends with `status: "unsupported"` |
| Server image analysis | **Not yet.** A Unity server image's analysis ends with `status: "unsupported"` |

## What to tell the user

- For a memory, spike or hitch question on a Unity server: say that AMS Insights does not analyse Unity captures yet,
  so there is no measured evidence to read. Do not use the Unreal mappings, and do not estimate numbers.
- For a build size question on a Unity image: say that AMS Insights does not analyse Unity server images yet.
- In both cases, offer capture setup (`insights-capture-setup.md`), which works for Unity, so captures are ready when
  analysis arrives. Any further advice is general Unity guidance, labelled **inferred**, not AMS Insights evidence.

## Error Handling

| Situation | Response |
|---|---|
| The capture or image has `status: "unsupported"` and `engine: "unity"` | Expected today. Say so; don't retry |
| `engine` is missing and the user says the server is Unity | Treat it as Unity. Say the engine was not confirmed by the API |
