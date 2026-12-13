<p align="center">
  <img src="assets/social.png" alt="FatalSmp — LifeSteal Minecraft Server banner" width="100%">
</p>

# FatalSmp — LifeSteal Minecraft Server

A Paper 1.20.1 LifeSteal survival server with a shop, auctions and Bedrock players.

| Status | Year | Role |
|---|---|---|
| Live | 2025 | Server owner |

## About

FatalSmp is a survival server on Paper 1.20.1 with a LifeSteal mode built on the LifeSteal plugin. Up to 50 players can join. PvP is on, and the view and simulation distances are both set to 6.

I set up and maintain the plugin stack, about 180 plugin files and folders. It covers an economy with a shop GUI and an auction house, crates, Vault and PlaceholderAPI, Multiverse worlds with WorldBorder and WorldGuard, anti-cheat and anti-bot checks, and Geyser with Floodgate so that Bedrock players can join. Discord and the Tebex store are linked too.

The server starts from a restart loop with Aikar's JVM flags. A small Python script applies SmartSpawner prices to the shop files, loading them with a safe YAML loader first.

## Highlights

- LifeSteal survival on Paper 1.20.1 for up to 50 players
- Economy stack: shop GUI, auction house, Vault, player points and Tebex store
- Bedrock players join through Geyser and Floodgate
- Restart loop with Aikar's JVM flags for a 12 GB heap
- Python helper that copies SmartSpawner prices into the shop files

## Stack

- Languages: Java, Python, YAML, Shell
- Tools: Paper 1.20.1, Skript, Geyser, Floodgate, LuckPerms, ItemsAdder, DiscordSRV, ProtocolLib

## Previews

![FatalSmp preview](previews/cover.webp)

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
