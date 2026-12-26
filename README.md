# MOUSE: P.I. for Hire — Archipelago

A quick heads-up: I made this project with AI, with help from friends who played through it and reported bugs along the way. It's an unofficial mod, so there may still be a few rough edges.

This lets you play MOUSE: P.I. for Hire in an Archipelago multiworld. You can find items for your friends in your game while they unlock weapons, abilities and other rewards for you in theirs.

## Features

- Randomized weapons, abilities, case clues and supplies.
- Up to 193 location checks, including collectibles and pickups.
- Shop hints, optional DeathLink and configurable progression.
- Finale assistance to help prevent softlocks.
- A desktop client for tracking checks, received items, hints and chat.

## Getting started

1. Download the version you want from the Releases tab.
2. Install BepInEx 5 (Windows x64, Mono) in your game folder.
3. Install the live plugin included in the release. If you're building from source, run `Install Live Plugin.cmd` with the .NET 8 SDK installed.
4. Give the multiworld host the included `.apworld` and your edited player YAML.
5. Open the AP client, connect to your room, and bind a dedicated new campaign.

If you're using the source release, run `Launch Client.cmd` with Python installed. See [START_HERE.md](START_HERE.md) for the full setup instructions.

## Compatibility

The mod is made for the supported Windows game build. It doesn't check Steam ownership, so unofficial copies may also work as long as they use a compatible build. No game files are included.

**v1.0.0** is the main release. The **v1.1.0 preview** is testing mission shuffle and Coffee/Spinach rewards. Only four mission unlocks are in the current preview, and the new power-ups still need in-game verification. Use a new seed for the preview and keep your original save backed up.

## Found a bug?

Open an issue and include your mod version, what happened, and any relevant logs. Please remove personal information before sharing them.

Thanks to everyone who's helped test this.
