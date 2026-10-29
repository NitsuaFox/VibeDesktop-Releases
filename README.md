# VibeDesktop

A native window layout app for macOS and Windows, made for a calmer desktop. Previously **Proper Mac Tiler**.

**[Download for macOS](https://github.com/NitsuaFox/VibeDesktop-Releases/releases/latest)**

Choose the **VibeDesktop DMG** in the release assets. Open it, drag **VibeDesktop** onto **Applications**, then open the installed app from Applications and eject the installer disk. Requires macOS 13 or later; supports Apple silicon and Intel.

## Windows

**[Windows installers and portable downloads](https://github.com/NitsuaFox/VibeDesktop-Releases/releases)**

Choose the **Windows installer (`setup.exe`)** in the newest Windows release, quit any running portable copy from its tray menu, and run Setup. It installs VibeDesktop for your Windows account, adds it to **Start** and **Installed apps**, and offers optional desktop shortcuts and launch at sign-in. No administrator prompt or separate .NET installation is needed. Windows 11 x64 is tested.

Existing preferences and workspaces are retained. Uninstall through Windows Settings > Apps > Installed apps; saved preferences remain for a future reinstall. The ZIP is a portable alternative: extracting and running its EXE does not install the app. The Windows installer and app do not have an Authenticode certificate; release signatures and checksums are included in the assets.

## Make room for your work

- Pick a layout, then drag a window anywhere into a section to snap it into place.
- Customize layouts visually: split a column, move dividers, merge sections and save your own arrangement.
- Set your preferred spacing, place several windows together and undo a placement.
- Keep the widget nearby, use keyboard shortcuts and optionally launch at login.
- Get an in-app notification when a signed update is available.

## First launch on macOS

VibeDesktop needs **Accessibility** access to move and resize windows. Use the app's **Open Accessibility Settings** button, add the installed app and enable it. Window titles and layout preferences stay on your Mac.

Current builds are locally signed and are not Apple-notarized. A new build can require removing the old Accessibility entry and adding the installed VibeDesktop app again, then quitting and reopening it.

## Moving from Proper Mac Tiler

Use **Check for Updates** in your existing app. Your saved layouts and settings carry across to VibeDesktop. The old update address remains available as a migration bridge.

## About this repository

This repository contains **public downloads, release notes and signed update feeds**. Application source is private. GitHub's automatically generated “Source code” archives contain this downloads repository, not the app; use the **Mac DMG** or **Windows Setup EXE** instead. The ZIPs remain available for in-app updates and portable use.

Sparkle on macOS and VibeDesktop's Windows updater verify their signed feeds and archives before installation. Third-party license notices are included in the app.
