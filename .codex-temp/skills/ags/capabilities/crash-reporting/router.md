---
last-verified: 2026-12-09
see-also:
- '[setup.md](setup.md)'
- '[investigate.md](investigate.md)'
- '[iam-authorization-preflight.md](../../references/security/iam-authorization-preflight.md)'
- '[adt.md](../../references/ecosystem/adt.md)'
---

# AGS Crash Reporter Capability Router

This router owns the AGS Crash Reporter inside the canonical `/ags` skill: crashes of a game client that are sent to AccelByte Gaming Services (AGS).

## Route Order

1. If the user wants to add or configure crash reporting in a game (Unreal or Unity), the `AccelByteCrashReporter` plugin, packaging, or why no crash arrives, route to `setup.md`.
2. If the user wants to see what crashed, read a crash or its log, fix a crash with the AGS CLI or the AGS API MCP, or check this month's crash usage, route to `investigate.md`.
3. If the question is only conceptual ("does AGS have crash reporting?"), answer from the next section, then name the two files above.

## What it is

AGS has its own crash reporter. The game plugin sends crashes to your AGS environment, AGS groups similar crashes, and you read them with the AGS CLI or the AGS API MCP.

Some plugin settings, log messages, the permission resource and the API spec name still say "ADT" (**Enable ADT**, `ADMIN:NAMESPACE:{namespace}:ADT`, `adt-core-service`). They refer to the AGS Crash Reporter. The exception is anything that names `ADT v1 (BlackBoxSDK)`, which refers to AccelByte Development Toolkit.

## Not this router

- A dedicated game server that crashed: `../ams/router.md`, or `/teammate` to explain why one server stopped.
- An Extend app that crashed: `/ags-extend`.
- Build distribution, crash video replay, playtests, the ADT Hub, the ADT CLI and SDKs, and the `BlackBoxSDK` plugin: `/adt`.
- Crash reporting in ADT, when the user names ADT, its Health portal, the ADT Hub or the `BlackBoxSDK` plugin: `/adt`. The "ADT" inside the AGS Crash Reporter names above does not count, and a question that names the AGS Crash Reporter or `AccelByteCrashReporter` stays here.

## Cross-Service Gates

- For a `401`, `403` or permission question, read `../../references/security/iam-authorization-preflight.md` first.
- Before live calls, run the auth freshness check of the tool you use.
