# Alien Factions: playtest builds

Alien Factions is a work-in-progress multiplayer shooter: alien factions fight over capture zones.
This repository only hosts **playtest builds** (Windows, 64-bit) and the **launcher** that installs and updates them.
It contains no source code.

## Get the game

1. Download **[AlienFactionsLauncher.exe](https://github.com/Manwell999/alien-factions-playtest/releases/latest/download/AlienFactionsLauncher.exe)**
   (also on the [Releases](https://github.com/Manwell999/alien-factions-playtest/releases/latest) page).
2. Run it. Windows SmartScreen may say "Windows protected your PC" because the launcher is not code-signed:
   click **More info**, then **Run anyway**.
3. The launcher downloads the game (about 1.3 GB the first time) into `%LOCALAPPDATA%\AlienFactions\game`.
   Later it only downloads the files that changed. It also updates itself.
4. Click **PLAY**.

The launcher needs nothing else installed. If the game needs the Microsoft Visual C++ runtime, the launcher installs it
(Windows asks for permission once). Without internet it still starts the version you already have.

## Buttons

- **PLAY**: the main menu. Set your name there, then PLAY to host a game or join one.
- **SOLO PRACTICE**: a match against bots on the map you pick at the top right. Difficulty and standing targets: PLAY, Practice tab. It pays no Clout.
- **HOST MATCH**: starts a match right away that friends can join.
- **JOIN**: type the host's address and click JOIN.
- **Check for updates**: looks for a newer build (it also checks every time the launcher starts).

## Playing with friends

**Hosting.** Click HOST MATCH. The first time, Windows Firewall asks whether AlienFactions may use the network:
click **Allow** (tick Private networks, and Public too if your PC's network is set to Public). The launcher asks your router to open UDP port 7777 (UPnP) and shows
the address to send to your friends, with a **COPY** button. The port is closed again when the match ends.

If the launcher says the port could not be opened:
- forward **UDP port 7777** on your router to your PC (search "port forwarding" plus your router model), then send
  friends your public IP address, or
- all install a virtual LAN tool such as [Tailscale](https://tailscale.com) and share your Tailscale IP (no port
  forwarding needed).

**Joining.** Type the address the host sent you into the JOIN box and click JOIN. Friends on the same home network
can use the host's local address (it looks like `192.168.x.x`) or the main menu's PLAY > JOIN A GAME.

## Maps

- **Chaat Orbit**: a dusk beach with a street food market, parked on an asteroid. The vendors are cranky and throw things at you.
- **Saucer Springs**: a quiet suburb under a glass dome. The homeowners' association owns the sky.

## Controls (keyboard + mouse)

| Key | Action |
|---|---|
| W A S D | Move |
| Mouse | Look / aim |
| Left Shift | Sprint |
| Space | Jump |
| Left Ctrl (hold) | Crouch; press while sprinting to slide |
| V or mouse side button | Dodge roll |
| Left / right mouse | Fire / alt-fire |
| R | Reload |
| 1 / 2 / 3, mouse wheel | Weapons (3 = power weapon) |
| Q E F C | Class abilities |
| B | Class menu |
| Shift + 1..5 | Sidekick weapon (Shift + 0 = automatic) |
| G | Taunt |
| Tab (hold) | Scoreboard |
| Esc | Pause menu (settings, leave, quit) |

Gamepads work too. Hold the zones to score; you earn XP and unlock new alien classes as you level up.
The full list is in `HOW_TO_PLAY.txt` (the launcher's "How to play" link).

These are development test builds: expect bugs.
