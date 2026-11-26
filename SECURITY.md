# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use [GitHub private vulnerability reporting](https://github.com/typhoonhealerfly/apex-fps-fix/security/advisories/new).

We aim to acknowledge reports within **48 hours** and ship a fix for confirmed critical issues within **7 days**.

## Official downloads only

Apex FPS Fix is distributed **only** through [GitHub Releases](https://github.com/typhoonhealerfly/apex-fps-fix/releases), winget and Scoop.
Every installer is code-signed and published with a SHA-256 checksum. Tools with the same name on other sites may contain malware.

## What the app can access

Apex FPS Fix reads and writes `videoconfig.txt`, its own backup folder in `%LOCALAPPDATA%\ApexFPSFix`, the DirectX shader cache and three Windows settings (power plan, Game Bar captures, GPU scheduling). It does not open the game process and has no telemetry. The only network request is the optional update check against GitHub Releases.
