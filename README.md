# ARK Ascended Server Manager

A simple Windows app for installing, running and configuring **ARK: Survival Ascended** dedicated servers.
One window for installing, settings, mods, players, backups and scheduled restarts.

## Download

**[Download the installer](https://github.com/Biggumzzz/ark-ascended-server-manager/releases/latest/download/ARK.Ascended.Server.Manager.Setup.exe)**

Run it and follow the steps. It installs for your Windows user only, so there is no administrator prompt, and adds
the app to the Start menu and the desktop. All versions and their change notes are on the
[Releases page](https://github.com/Biggumzzz/ark-ascended-server-manager/releases).

Your browser may say the file is not commonly downloaded, and Windows may show "Windows protected your PC" the first
time, because the app is not code-signed. Choose **Keep**, then **More info** and **Run anyway**.

## What it does

- Installs and updates the server through SteamCMD, with a progress bar
- Start, restart and shut down with a countdown and in-game warnings
- The main game settings in plain language, with search; tick a setting to write it, untick to remove it
- Mods by CurseForge project ID
- Live players and chat, kick and ban
- World backups, restore and wipe; scheduled restarts; restart after a crash
- Several servers side by side, each with its own profile
- Keeps watching your servers from the tray when you close the window
- Tells you when a new version is out, shows what changed, and updates itself

## Requirements

- Windows 10 or 11 (64-bit). The window uses Microsoft's WebView2 runtime, which Windows 11 includes; the installer
  adds it on Windows 10 PCs that do not have it yet
- Enough disk space and memory for each server
- For players outside your home network: forward the game port (UDP 7777 by default) on your router.
  Do not forward the RCON port.

## Using it

Closing the window does not close the app: it stays by the clock and keeps watching your servers, so crash recovery,
scheduled restarts and backups carry on. Click its icon to open the window again. To close it completely, right-click
the icon and choose **Quit**. Your servers keep running either way.

## Updates

The app checks this page for a newer version when it starts and every few hours while it is running. When there is
one, a notice appears at the top with the change notes and an **Update now** button. The app then closes and reopens
by itself, and your servers keep running throughout.

## Where things are kept

- Your settings: `%APPDATA%\ArkAscendedServerManager`
- Tools and temporary files (safe to delete): `%LOCALAPPDATA%\ArkAscendedServerManager`
- Each server's files and worlds: the install folder you choose. Backups go in an `ARK Ascended Server Backups` folder beside it.

To remove the app, quit it from the tray and uninstall it from Windows Settings, under Installed apps. The uninstaller
asks whether to remove your settings as well. Your servers' own files and backups are never touched.

## Privacy

No account, no sign-in and no tracking. The app connects to Valve to download the server, to Microsoft only if you
install the Visual C++ runtime from it, and to GitHub to check for a new version.

## Disclaimer

An independent tool, provided as it is without warranty. Keep backups of worlds you care about.
Not affiliated with or endorsed by Studio Wildcard, Snail Games, Valve or CurseForge.
ARK and ARK: Survival Ascended are trademarks of their owners.
Third-party notices are in [LICENSES.txt](LICENSES.txt) and inside the app under **Licences**.
