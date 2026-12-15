# Aeguard

**Local, tamper-evident activity monitoring for macOS and Windows, by [Astragar](https://astragar.com).**

Aeguard learns your computer's known-good baseline and records what changes: files, processes, network connections, USB devices and AI-agent activity. Where possible, each event is tied to the process or agent responsible.

### [⬇ Download the latest version of Aeguard](https://github.com/Astragar-Limited/aeguard-app-releases/releases/latest)

Aeguard is free to download and use.


## What Aeguard does

Aeguard watches your machine for signs of tampering — unauthorised file changes, suspicious processes, compromised dependencies, misconfigured code-signing — and records a cryptographically verifiable timeline of what happened. Everything runs locally; no data leaves the device unless you explicitly connect it to Astragar VRM.

- **Append-only forensic ledger** — every detected event is hash-chained (BLAKE3) so a single modified entry invalidates the chain.
- **File-integrity baseline** — tracks critical paths and reports changes in real time.
- **Endpoint Security integration (macOS)** — uses Apple's Endpoint Security framework for kernel-mediated process and file telemetry.
- **Agent-presence detection** — identifies installed and running AI agents / coding assistants / MCP tools on the machine.
- **Alert rules + rule packs** — ship with sensible defaults, extensible for your environment.
- **Full-text event search** — search months of events locally, no backend required.

---

## Built-in scanners

Aeguard continuously checks your machine for risks and records what it finds in the local timeline. Everything runs on-device - nothing is uploaded.

- **Catch vulnerable dependencies** across every project on the machine, flagging packages with known CVEs before they're exploited.
- **Spot outdated and unmaintained libraries** that no longer receive security patches.
- **Detect tampered or unsigned binaries** running on your system, including ones impersonating trusted apps.
- **Verify code-signing and notarisation** on every installed application and alert on mismatches or revoked certificates.
- **Watch critical files and directories** for unauthorised changes in real time.
- **Identify installed AI agents and developer tools** — including Model Context Protocol (MCP) servers — and what they're allowed to do.
- **Flag misconfigured local services** exposing ports, debug endpoints, or default credentials.
- **Correlate suspicious activity** across processes, files, and network endpoints to surface attack patterns rather than isolated noise.
- **Build a baseline of normal behaviour** on each machine and alert when something deviates.
- **Produce an append-only, cryptographically verifiable record** of every finding — tamper-evident for audits and incident response.

Findings surface in the local dashboard. If you connect Aeguard to Astragar VRM (see below), the same findings also flow into the centralised fleet view.

---

## Downloads

These links always point to the current release.

| Platform | Installer | Download |
| --- | --- | --- |
| macOS (Apple Silicon and Intel) | Disk image (`.dmg`) | [Download for Mac](https://dl.aeguard.app/Aeguard-latest-mac.dmg) |
| Windows (64-bit) | Setup program (`.exe`) | [Download for Windows](https://dl.aeguard.app/aeguardwin-setup.exe) |
| Windows (64-bit, managed deployment) | MSI package (`.msi`) | [Download MSI](https://dl.aeguard.app/aeguardwin.msi) |

For earlier versions and release notes, see [all releases](https://github.com/Astragar-Limited/aeguard-app-releases/tags).


## Installation

### macOS (12 Monterey or later)

1. Open `Aeguard-latest-mac.dmg`.
2. Drag **Aeguard** into **Applications**.
3. Launch Aeguard. On first run, macOS asks you to approve the Endpoint Security system extension — click **Open System Settings** and enable it under **Privacy & Security → Extensions → Endpoint Security Extensions**.
4. Return to Aeguard; the dashboard opens once the extension is active.

### Windows (10 build 19041 or later; Windows 11)

**Interactive install (EXE):**
1. Run `aeguardwin-setup.exe`.
2. Accept the User Account Control prompt.
3. Follow the installer.


---

## Updates

Aeguard checks for new versions and lets you know when one is ready to install. You can also check in the app under **Help → Software updates**.

## Enterprise — Astragar VRM integration

Aeguard is the local agent. **Astragar VRM** is the centralised cloud dashboard that lets a security team pull scan results, forensic timelines, and risk analysis from an entire fleet of Aeguard installations into a single account.

With Astragar VRM, a subscribed organisation can:

- Enrol multiple Aeguard installations under one Astragar account.
- Stream scan findings and detected events into the central dashboard.
- Run cross-machine risk correlation (lateral-movement signals, shared-dependency CVEs, agent-tool drift).
- Produce compliance reports.

> **Astragar VRM is launching soon.** For early-access enrolment, pricing, or a demo, contact [sales@astragar.com](mailto:info@astragar.com) or visit [astragar.com](https://astragar.com).

Aeguard on its own remains fully functional and free. Astragar VRM is an optional layer on top — nothing in Aeguard stops working if you never connect it.

---

## Support

- **Download or installation problems:** [open an issue](https://github.com/Astragar-Limited/aeguard-app-releases/issues). Please don't include personal or confidential information.
- **Product questions:** email [aeguard@astragar.com](mailto:info@astragar.com).
- **Security vulnerabilities:** report them privately to [aeguard@astragar.com](mailto:info@astragar.com). Please don't open a public issue.

## About this repository

This repository hosts official Aeguard installers and release notes. It does not contain the application's source code.

[Product page](https://astragar.com/aeguard) · [Privacy policy](https://astragar.com/aeguard/privacy)

---

<sub>© 2026 Astragar Limited. All rights reserved. "Aeguard" and "Astragar" are trademarks of Astragar Limited.</sub>