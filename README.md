# OrangSync

A small Minecraft client mod that keeps your mods and configs equal to a pack that a friend shares with [OrangLauncher](https://launcher.oranges.lt). You do not need OrangLauncher yourself.

## How it works

1. Open the invite link and download the pack for your launcher.
2. Import it and press Play.
3. Choose Join. The mods download and the game starts with them.

After that it looks for changes each time you start the game. If the pack got new mods, it asks first. Without internet the game starts with what you have.

Some mods, for example Sodium, can only be added while the game is closed. Then the game closes by itself and a window tells you when to press Play again. Fabric and Quilt need this for every mod change.

If the game shows an error after that, choose "Go back to my old mods" in the same window. The next update comes when a host changes the pack.

## Your own files

- Mods you added stay. If one can not run next to the pack, it is moved to `.orang-sync/aside` in the game folder.
- Settings you changed stay as you left them.
- A mod you disabled stays disabled.
- If you leave the pack or it ends, your files stay.

To leave, delete the `.orang-sync` folder and the mod.

## What it sends

The people who run the pack see the player name you join with. Mods come only from Modrinth, and each file is checked before it is used. There is no tracking and no self update.

## Versions

This is a test version.

| Loader | Minecraft |
| --- | --- |
| Fabric (loader 0.14 or newer) | 1.18 and newer |
| Quilt | 1.20.1 and newer |
| NeoForge | 1.21.1 and newer |
