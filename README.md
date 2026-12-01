# DBD-style Minecraft Mod (Forge 1.20.1)

A multiplayer Dead-by-Daylight-inspired minigame prototype for Minecraft 1.20.1 / Forge 47.x / Java 17.

## Current project status

This repository is the initial source scaffold. It is **not yet a complete playable release** and no compiled JAR is included yet.

Planned gameplay:
- 45-second lobby countdown
- 15-minute round
- Random killer selection
- 15-second killer freeze/blindness period
- Survivor and killer spawn points
- Eight shared generators
- Five-stage skill checks with increasing speed
- Server-authoritative round and generator state

## Build

1. Install a Java 17 JDK.
2. Open this repository as a Gradle project (or use the Forge 1.20.1 MDK).
3. Run `gradlew build` (Windows) or `./gradlew build` (Linux/macOS).
4. The mod JAR will be in `build/libs/`.

## Multiplayer

Gameplay state must be owned by the logical server. Client screens are presentation only; requests are validated server-side. Install the same mod version on the client and dedicated server.

## Coordinates

Spawn coordinates and map setup are intended to be configurable in a later implementation. The initial scaffold does not yet implement the complete match loop.
