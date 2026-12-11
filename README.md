# Awaken: Marvel vs. Capcom: Clash of Super Heroes

Awaken runs AI sparring opponents and an in-game overlay inside Marvel vs. Capcom: Clash of Super Heroes. It is distributed by Trygentic, Inc. and is in beta.

This repository holds the release notes, license, and public builds. It does not hold source code.

## Install

Install and launch through the Unrest Launcher. Download Unrest from [unrest.ai/download](https://unrest.ai/download), sign in, open the Awaken Games directory, and install Marvel vs. Capcom: Clash of Super Heroes.

## Required game data

Place your arcade ROM file `mvsc.zip` (Europe 980123 arcade ROM set) in the ROM location configured in the Unrest Launcher or pass its path when launching.

We do not provide a ROM. Do not ask us where to get one. Obtain your own legal copy.

## Features

- Four AI difficulty levels: Beginner, Intermediate, Expert, and Master.
- In-game menu and live overlay showing match and decision state.
- Shared configuration with the Unrest Launcher.

## Platforms

Release `v0.1.0-beta.1` currently attaches macOS Apple Silicon (`macos-arm64`) archives. Windows and Linux builds are coming in follow-up CI releases.

## License

The Awaken runtime binaries in this release are distributed in binary form under the Awaken Runtime License in [LICENSE.md](LICENSE.md). Personal, non-commercial use is free. Commercial use requires a paid Trygentic subscription. You may not redistribute the runtime, extract its models or decision logic, or bypass its license checks. The license text in [LICENSE.md](LICENSE.md) governs.

The optional `libcps2core_mvsc` shared library is licensed under the GNU General Public License v3.0 only (GPL-3.0-only). See [LICENSE.md](LICENSE.md) for details.

## Problems and feedback

Report problems on the [Issues](https://github.com/trygentic/awaken-mvc1/issues) page. Do not attach ROM files or game data.
