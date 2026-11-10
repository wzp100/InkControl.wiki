<p><img src="https://github.com/wzp100/InkControl/blob/main/docs/brand/mark.svg?raw=true" width="56" alt="InkControl"></p>

# InkControl knowledge base

[简体中文](https://github.com/wzp100/InkControl/wiki/Home) · [Project](https://github.com/wzp100/InkControl/blob/main/README.en.md) · [Machine-readable index](https://github.com/wzp100/InkControl/blob/main/docs/wiki/knowledge-index.json)

For the **Hisense A5 Pro 经典版 (Classic Edition), monochrome screen**. This versioned, offline-readable Wiki explains usage, code, experimental findings, and open questions. Original experiments and device backups remain in the local workspace.

> **Use a spare/test device and back up important data off the phone before proceeding. Boot failure, data loss, or unrecoverable damage is possible; rollback is not a recovery guarantee. Read the [full risks and disclaimer](https://github.com/wzp100/InkControl/wiki/getting-started.en#risks-and-disclaimer).**

| Chapter | Contents |
| --- | --- |
| [Getting started](https://github.com/wzp100/InkControl/wiki/getting-started.en) | Installation, scopes, defaults, upgrades, languages |
| [Agent handbook](https://github.com/wzp100/InkControl/wiki/agent-handbook.en) | Reading order, authority, task recipes, handoff |
| [Device and display](https://github.com/wzp100/InkControl/wiki/device-and-display.en) | Compatibility, pixels to scans, modes versus waveforms |
| [Algorithms](https://github.com/wzp100/InkControl/wiki/algorithms.en) | Supported choices, video activation, hysteresis |
| [Architecture](https://github.com/wzp100/InkControl/wiki/architecture.en) | Responsibilities, configuration, IPC, acknowledgements, restoration |
| [Operations](https://github.com/wzp100/InkControl/wiki/operations.en) | GPU fallback, first-fault evidence, framework and mode diagnosis |
| [Research](https://github.com/wzp100/InkControl/wiki/research.en) | Completed work, measurements, unsuccessful approaches, limitations |
| [Build and release](https://github.com/wzp100/InkControl/wiki/build-and-release.en) | Cloud compilation, signing, automatic releases, versioning |
| [Evidence and status](https://github.com/wzp100/InkControl/wiki/evidence.en) | Timeline, validation scope, known issues, sources |
| [Glossary](https://github.com/wzp100/InkControl/wiki/glossary.en) | HWC, waveform, scan, hysteresis, revision |

Agent reading order: **handbook → evidence → architecture → task chapter → relevant code**. An old summary alone is insufficient for deployment decisions.

## Native GitHub Wiki

Read the [native GitHub Wiki](https://github.com/wzp100/InkControl/wiki/Home.en), with Chinese and English navigation. The source of truth stays in `docs/wiki` for review and offline agent access. Export with `python tools/export_wiki.py --destination out/native-wiki-<unique-id>`; commit the 22 pages plus sidebar/footer to the separate `InkControl.wiki.git` repository. Never edit both copies independently. The exporter creates files only; publication requires a separate Git push.

Implementation, standalone-kernel validation, device smoke tests, reboot checks, panel evaluation, and long-term tests are distinct evidence levels. `Rxx` references resolve through the [source index](https://github.com/wzp100/InkControl/blob/main/docs/wiki/knowledge-index.json), which records repository sources and hashes for workspace-only reports.

The recorded device runs the 0.3.0-rc1 app and backend since the 2026-11-11 smoke test (previously rc10 app + rc10-gpu-fix1). New signing starts at rc13. Read `AndroidManifest.xml` for the current source version and Release attachments for exact build evidence. Documentation is not authorization to install, mount, flash, or reboot a device.
