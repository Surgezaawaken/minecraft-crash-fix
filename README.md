<div align="center">
<img src="assets/hero.svg" alt="Cinderfall Crash Compass banner" width="860">
<h1>Cinderfall Crash Compass</h1>
<p><strong>Desktop app around minecraft crash fix</strong></p>
<p>A calm offline reader that turns a messy crash log into a plain findings report.</p>

<a href="https://surgezaawaken.github.io/minecraft-crash-fix/#download"><img src="https://img.shields.io/badge/get-the%20build-c084fc?style=flat-square" alt="Get the build"></a>
<a href="https://surgezaawaken.github.io/minecraft-crash-fix/"><img src="https://img.shields.io/badge/landing-page-c084fc?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-c084fc?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-c084fc?style=flat-square" alt="MIT license">
</div>

## In one screen

Cinderfall Crash Compass covers **minecraft crash fix** as a local desktop tool. Six jobs, one window, nothing that phones home. Profiles live next to the app, updates replace one archive, and the whole thing assumes an offline, single-player session.

## Everything included

| Feature | What it does |
|---|---|
| **Crash log analysis** | Parses the supplied crash log into sections, separates the root cause from follow-on errors, and highlights the lines worth reading first. |
| **Mod conflict detection** | Compares loaded mod identifiers and reported failures to surface pairs that clash, with the log line that points at each one. |
| **Missing dependency detection** | Lists required mods that never loaded, shows which entry asked for them, and groups the gaps so you can fix them in. |
| **Forge and Fabric compatibility checks** | Reads loader and mod metadata for mismatched game versions and loader families, then marks entries that cannot work together. |
| **One-click config backup** | Copies your current config set to a dated folder before you change anything, so a bad edit is easy to reverse later. |
| **Readable findings report** | Turns the raw log into a short report with plain headings, per-finding evidence, and a checklist you can follow in order. |

## What it avoids

The goal was a tool small enough to read through in a minute. Anything that needed a server, an account or a second download was cut.

- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Quiet by default.** No notifications, no autostart clutter.
- **Reversible.** Any change can be undone before the next launch.

## How it works

1. **Point at the log.** Choose the crash log from your last launch. The tool reads it locally and never uploads anything to.
2. **Review the findings.** Work through the report: conflicts, missing dependencies, and version mismatches appear as separate, clearly labeled cards.
3. **Back up and adjust.** Save a dated config backup, then make the changes the report suggests and relaunch your single-player world.

After the third step the app is idle until you open it again. Saved values carry over to the next session.

## Where the build lives

Everything ships from one address: [https://surgezaawaken.github.io/minecraft-crash-fix/](https://surgezaawaken.github.io/minecraft-crash-fix/). No mirror list, no installer wizard - the button there is the release for 1.0.0.

Elevate on the first start only when the app cannot create its folder. Ordinary launches are fine afterwards.

## Usage notes

- Built for offline, single-player worlds only; it does not interact with multiplayer servers or anti-helper systems.
- It reads logs and metadata and writes a report; it does not alter gameplay or grant.
- Config backups are yours to keep and restore; the tool never deletes your existing settings.
- No network features are required for analysis, so your logs stay on your machine.
- Use it on worlds you own and with mods whose licenses allow local inspection.

Everything here assumes your own saves on your own machine. Online modes are outside what the app supports.

## Runtime needs

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Space | One folder you can write to; profiles stay inside it |
| Runtime | No separate runtime, no account, no subscription |
| Windows 10 or 11, 64-bit |
| A crash log from a Forge or Fabric. |
| Read access to your mods and config folders |
| No internet connection required for analysis |

## Questions

<details>
<summary>Does this work with both Forge and Fabric?</summary>

Yes. It reads loader and mod metadata from either family and flags entries that mix versions or loaders in a way the log shows as incompatible.
</details>
<details>
<summary>Will it fix the crash automatically?</summary>

No. It explains what the log shows and suggests an order of changes. You decide what to adjust in your own setup and relaunch when ready.
</details>
<details>
<summary>Is my crash log uploaded anywhere?</summary>

No. Analysis runs locally, and the findings report is written to your machine. No network connection is needed to read a log.
</details>
<details>
<summary>What does the config backup include?</summary>

A dated copy of your current config set is created before you make changes, so you can compare or restore it if a later edit causes.
</details>
<details>
<summary>Can it find a missing dependency?</summary>

It groups required mods that failed to load and shows which entry requested them, which usually points straight at the gap in your setup.
</details>
<details>
<summary>Is this an official Minecraft tool?</summary>

No. Cinderfall Crash Compass is an independent utility that reads logs. It is not affiliated with or endorsed by Mojang or any loader project.
</details>

## No endorsement

Cinderfall Crash Compass is maintained separately from any studio. Trademarks referenced belong to their owners. Stick to supported offline modes and save a backup first.

## How people look for it

minecraft crash fix, minecraft crash log reader, mod conflict detector minecraft, missing dependency minecraft, forge fabric compatibility check, minecraft crash report tool, offline minecraft crash analysis, minecraft, crash-log, mod-conflicts, forge, fabric, dependency-check, windows-utility, offline-tool, single-player, log-analysis

<sub>1.0.0 - 2026 - MIT licensed</sub>
