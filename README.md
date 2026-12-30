# NeatVideo Auto: installers

NeatVideo Auto builds a Neat Video noise profile for every clip of a DaVinci Resolve timeline,
one clip after another.

This repository holds the Windows installers only. Get the newest one from
[Releases](../../releases/latest).

## Install

1. Download `NeatVideoAuto-Setup-<version>.exe` from the latest release and run it.
2. Windows may show "Windows protected your PC" because the installer isn't signed yet:
   click **More info**, then **Run anyway**.
3. Open **NeatVideo Auto** from the Start menu.

It installs for your Windows user only and needs no administrator rights and no Python.

## You need

- Windows 10 or 11 (64-bit)
- DaVinci Resolve Studio, with **Preferences > System > General > External scripting using** set to **Local**
- Neat Video 6 for OFX
- Windows' English text recognition (Settings > Time & language > Language & region > add
  English (United States) with "Optical character recognition")

## Updating

An installed copy looks here for a newer version: the home screen has **Look for updates**.
Installing a newer version over an older one keeps your settings and history.

## Checking a download

Each release lists the SHA-256 of its installer. To check a file you downloaded:

```powershell
Get-FileHash .\NeatVideoAuto-Setup-<version>.exe -Algorithm SHA256
```
