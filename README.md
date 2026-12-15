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

**Run your servers**

- Installs and updates the server through SteamCMD, with a progress bar
- Start, restart and shut down with a countdown; players are warned in the game's chat and the world is saved first
- Update and verify the game's files during a restart, with one tick
- Update / Verify a stopped server straight from its bar on the home page
- Several servers side by side, each with its own profile; start, restart or shut down all of them at once
- A home page that shows every server at a glance, one bar each: its name and in-game name, status, map, players,
  uptime, CPU, memory, next restart or update, and cluster
- The address players join with on every server bar, copied with one click
- Needs manual attention: one board for anything the manager cannot sort out itself, such as a server that keeps
  going down, a failed backup, or a game update for a server that does not update itself
- Activity for each server, or all of them: everything coming up in the next 24 hours and everything that happened
  in the last 24, with filters and search
- Switch from one server to another from any page
- Keeps watching your servers from the tray when you close the window
- A clean, modern look with subtle movement between pages, which you can switch off in Manager settings

**Keep them running by themselves**

- Automatic game updates: checks Steam, warns players, saves, updates and starts the server again
- Restarts on a daily schedule, and always restarts a server that goes down
- Postpone or cancel a single scheduled restart, put it back if you change your mind, and skip one automatically
  when the server restarted recently
- Postpone a game update that is about to restart a server, as often as you need
- Opens with Windows if you want it to, and starts the servers you choose

**Protect your worlds**

- Scheduled backups to a folder you choose, on another drive if you like, with restore
- A backup just before each game update, if you want one
- Auto-save restore points: roll a world back to one of the game's own recent saves
- Wipe a world when you want a fresh start

**Set them up**

- The main game settings in plain language, with search; tick a setting to write it, untick to remove it
- See at a glance what you have changed: a count for each section, the game's default beside every value and a "Ticked only" view
- Crossplay: choose which players can join, PC on Steam, PC on the Microsoft Store or Game Pass, Xbox and PlayStation
- Mods by CurseForge project ID
- Clusters, for moving characters, items and dinos between your servers, on one PC or across several
- Admin list and whitelist, with players who are online offered as you type
- Search in every long list: settings, mods, admins, whitelist and banned players
- Copy settings from one server to another, choosing exactly which parts: gameplay, mods, admins and bans, schedules, messages and more. Names, the map, ports and passwords are never copied
- Export a server's setup to a file and import it elsewhere, with the same choice of parts

**Players**

- A live game feed with chat, joins and server events, and the manager's own log beside it
- Online players with kick, ban and unban
- Recently seen: everyone who left in the last 7 days, so you can still ban them or copy their ID
- Send chat messages and admin commands
- Scheduled chat messages, such as your Discord link or the rules, sent every 15 minutes to every 3 hours

**Discord**

- A status card for each server: one message in your channel that always shows its current state, players and map

**The app itself**

- Tells you when a new version is out, shows what changed, and updates itself

## Requirements

- Windows 10 or 11 (64-bit). The window uses Microsoft's WebView2 runtime, which Windows 11 includes; the installer
  adds it on Windows 10 PCs that do not have it yet
- Enough disk space and memory for each server
- For players outside your home network: forward the game port (UDP 7777 by default) on your router.
  Do not forward the RCON port.

## Using it

Closing the window does not close the app: it stays by the clock and keeps watching your servers, so crash recovery,
scheduled restarts, automatic updates, backups and the Discord status card carry on. Click its icon to open the window again. To close it completely, right-click
the icon and choose **Quit**. Your servers keep running either way.

## Updates

The app checks this page for a newer version when it starts and every few hours while it is running. When there is
one, a notice appears at the top with the change notes and an **Update now** button. The app then closes and reopens
by itself, and your servers keep running throughout.

## Where things are kept

- Your settings: `%APPDATA%\ArkAscendedServerManager`
- Tools and temporary files (safe to delete): `%LOCALAPPDATA%\ArkAscendedServerManager`
- Each server's files and worlds: the install folder you choose. Backups go in an `ARK Ascended Server Backups`
  folder beside it unless you choose another folder.

To remove the app, quit it from the tray and uninstall it from Windows Settings, under Installed apps. The uninstaller
asks whether to remove your settings as well. Your servers' own files and backups are never touched.

## Privacy

No account, no sign-in and no tracking. The app connects to Valve to download the server, to Microsoft only if you
install the Visual C++ runtime from it, and to GitHub to check for a new version. It posts to Discord
only if you give it a webhook address, and only to that address.

## Disclaimer

An independent tool, provided as it is without warranty. Keep backups of worlds you care about.
Not affiliated with or endorsed by Studio Wildcard, Snail Games, Valve or CurseForge.
ARK and ARK: Survival Ascended are trademarks of their owners.
Third-party notices are in [LICENSES.txt](LICENSES.txt) and inside the app under **Licences**.
