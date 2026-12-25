# FreqSmith

**Forge your sound.**

**Website: [freqsmith.dangeeklab.ca](https://freqsmith.dangeeklab.ca/)** · [Français](README.fr.md)

FreqSmith is a system-wide audio equalizer for Windows. Draw a curve, hear it everywhere: games, music, calls, video. It ships with its own audio engine (FreqSmithEngine), so no other equalizer software is required.

![FreqSmith](assets/hero.jpg)

![The curve editor and Chat mix](assets/main.png)

> **Public beta.** FreqSmith is looking for testers. Download it, use it, and tell us what breaks or what is missing.

## Download

Get the latest installer from the [Releases page](../../releases/latest).

Each release lists the **SHA-256 checksum** of the installer. Verify it before running:

```powershell
Get-FileHash .\FreqSmith.Beta.<version>-x64.setup.exe -Algorithm SHA256
```

Requirements: Windows 10 or 11, 64-bit.

## Features (Beta)

- Curve editor: drag points, mouse wheel for Q, table view, undo/redo
- Manual preamp and bypass
- Built-in presets (Voice, Game, Film) and one personal preset (My Sound)
- Import of presets from other equalizers (`.peace`, `.txt`)
- Global shortcuts and on-screen overlay
- Tray icon, start with Windows, single instance
- Pick the output device
- Optional CPU/RAM counter
- English and French interface, dark and light theme

The source code is closed. This repository only holds the downloads, the documentation and the issue tracker.

## Privacy: what the Beta sends

This is the screen shown at first launch:

![Beta consent screen](assets/consent.png)

The Beta is free in exchange for anonymous usage statistics. A screen at first launch lists exactly what is collected; you must accept to use the Beta. Full details in [PRIVACY.md](PRIVACY.md).

In short:

- **Statistics, at each start:** a random per-installation ID, app version, whether the equalizer is on, number of bands, Windows version, country and region (derived server-side; your IP address is not stored), and an error log with file paths and user names removed.
- **Crash reports:** only if you click "Send", after seeing exactly what would be sent.
- **Not collected:** name, email, hardware identifier, IP address, audio content.

## Feedback

- Bug or idea: [open an issue](../../issues/new/choose)
- Question or chat: [Discussions](../../discussions)

## Editions

Beta (free, public), Trial (14 days, same features as the paid edition) and Paid. The Beta ends on a fixed date; the installer and the in-app notice tell you when.
