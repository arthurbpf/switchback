# Switchback

Switchback is a lightweight Minecraft Java 26.4.1 modpack for Fabric Loader 0.20.1, focused on cooking, fast travel, and performance. Terralith adds new Overworld biomes and terrain.

Import the `.mrpack` from the [latest release](https://github.com/arthurbpf/switchback/releases/latest) into a Modrinth-compatible launcher. Start a new world if coming from Moonrail 1.1.0 (Minecraft 1.20.1).

The pack includes Iris and three shader choices: Complementary Reimagined for a detailed, vanilla-inspired look, Complementary Unbound for more dramatic lighting, and Mellow for a lighter, painterly look. Select one in **Options → Video Settings → Shader Packs**.

Distant Horizons extends the view by rendering faraway terrain at lower detail. On multiplayer servers without Distant Horizons, it builds that view from terrain your client has already received as you explore.

After editing the Packwiz source, refresh the index and export the pack:

```sh
packwiz refresh
packwiz modrinth export --output Switchback-1.0.2.mrpack
```
