# Better Block Sounds Fork

[Download on CurseForge](https://www.curseforge.com/minecraft/mc-mods/better-block-sounds-fork)

This is a fork of [Ordana's Better Block Sounds](https://www.curseforge.com/minecraft/mc-mods/better-block-sounds). It supports newer Minecraft versions and does not require Architectury API.

### Customize block sounds (2.0.0+)

Install [YetAnotherConfigLib](https://modrinth.com/mod/yacl) for the in-game editor. On NeoForge, open the mod's **Config** screen; on Fabric, install [Mod Menu](https://modrinth.com/mod/modmenu) as well and choose **Configure**. Both are optional.

- **Block Rules**: add, remove, and reorder rules for individual blocks and block tags.
- **Manage Sound Types**: add, rename, and delete types, and preview the blocks using them.
- **Vanilla Sound Types**: customize the original Minecraft sound types.
- **Custom Sound Types**: set volume, pitch and sounds for breaking, stepping, placing, hitting, and falling.

Click **Save** to apply changes without restarting.

### Manual configuration

The mod creates `config/bbsf/sounds.json` on first launch. A simplified example:

```json
{
  "sound_types": {
    "my_stone": {
      "volume": 1.0,
      "pitch": 0.9,
      "break": "minecraft:block.deepslate.break",
      "step": "minecraft:block.deepslate.step",
      "place": "minecraft:block.deepslate.place",
      "hit": "minecraft:block.deepslate.hit",
      "fall": "minecraft:block.deepslate.fall"
    }
  },
  "rules": [
    { "target": "minecraft:stone", "sound_type": "my_stone" },
    { "target": "#bbsf:stone_bricks", "sound_type": "my_stone" }
  ]
}
```

A rule can target one block ID or a tag prefixed with `#`. If several rules match, the last one wins. Keep the existing entries you need. After editing, restart Minecraft or use `/bbsf reload` on Fabric.

Datapacks can extend the built-in tags. Existing configurations are preserved when updating. See [the configuration guide](https://github.com/ludwici/BetterBlockSounds/blob/1.21.1/SOUND_CONFIG.md) and [built-in tags](https://github.com/ludwici/BetterBlockSounds/tree/1.21.1/src/generated/resources/data/bbsf/tags/block) for examples.

## Links and badges

![versions](https://cf.way2muchnoise.eu/versions/1232054.svg)

![neoforge](https://github.com/thomasglasser/thomasglasser/blob/main/files/badges/cozy/supported/neoforge_64h.png?raw=true)
![fabric](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/supported/fabric_64h.png)

[![patreon-singular](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/donate/patreon-singular_64h.png)](https://www.patreon.com/ludwici)
[![kofi-singular](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/donate/kofi-singular-alt_64h.png)](https://ko-fi.com/ludwici)

Check my other mods:  
[![carpet-variants](https://i.imgur.com/G1XpmL4.png)](https://www.curseforge.com/minecraft/mc-mods/carpet-variants)
[![mob-loot-variants](https://i.imgur.com/n1X16BM.png)](https://www.curseforge.com/minecraft/mc-mods/mob-loot-variants)
