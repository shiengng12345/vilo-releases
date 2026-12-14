# Vilo

Vilo is a code editor for Macs with Apple silicon.

## Install

Download `Vilo_aarch64.dmg` from the [latest release](../../releases/latest), open it and drag
Vilo to Applications. Vilo isn't notarized by Apple yet, so the first time you open it macOS
stops it: open System Settings › Privacy & Security and click Open Anyway.

## Updates

Vilo › Check for Updates… finds a newer version here, downloads it, checks that the same
developer signed it as the copy you have, and installs it. To have Vilo check on its own, tick
"Check for updates automatically" in that window, or set `"auto_update": true` in your settings.

## Source

Each release carries the source code it was built from, `vilo-<version>-source.tar.gz`. Vilo is
licensed under the GNU General Public License, version 3; see LICENSE.
