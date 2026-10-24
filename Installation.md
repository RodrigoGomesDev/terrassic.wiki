# Installation

## Requirements

- Minecraft Java Edition 1.20.1.
- Java 17 or a compatible runtime supplied by your launcher.
- A matching Fabric or Forge installation.

## Fabric

Install the Fabric versions of all of these mods for Minecraft 1.20.1:

| Mod | Version used in the development build |
| --- | --- |
| Architectury API | 9.2.14 |
| GeckoLib | 4.8.4 |
| Fabric API | 0.92.6+1.20.1 |

Place `terrassic-fabric-0.2.0.jar` and the dependency JARs in the instance's `mods` folder. These dependency versions describe the development configuration; they are not a claim that every other version is incompatible.

## Forge

Install the Forge versions of Architectury API 9.2.14 and GeckoLib 4.8.4 for Minecraft 1.20.1. Place them and `terrassic-forge-0.2.0.jar` in the instance's `mods` folder.

Do not install Fabric API in a Forge instance. Install only the Terrassic JAR matching your loader.

## Multiplayer

Terrassic is required on both the server and each player's client. Use the same Terrassic version, Minecraft version, and loader across the server and clients, with the appropriate dependencies installed on both sides.

## Updating

1. Stop the game or server.
2. Back up your world and configuration.
3. Remove the previous Terrassic JAR.
4. Install the new JAR for your loader and check its dependency requirements and changelog.
5. Start the game and check for errors.

Avoid opening a modded world without its required mods. Removing Terrassic can remove its content from the world.
