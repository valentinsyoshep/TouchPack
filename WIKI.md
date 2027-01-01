# TouchPack Wiki

## 1. Requirements
| | |
|---|---|
| Required | Purpur or Paper 1.21.11, Java 21 |
| Optional | PlaceholderAPI (text placeholders), AuraSkills (mana bar), Vault + economy plugin (balance), ViaVersion, Floodgate, a LobFile account (pack hosting) |

## 2. Installation
1. Put `TouchPack.jar` in `plugins/`.
2. In `config/paper-global.yml` set:
```yaml
block-updates:
  disable-noteblock-updates: true
```
3. Do not run Oraxen or MythicHud at the same time.
4. Start the server. `plugins/TouchPack/` is created with examples.
5. For players to receive the pack, edit `config.yml`:
```yaml
lobfile:
  enabled: true
  api-key: "YOUR_KEY"
```
6. Run `/tpack reload`. Never publish your API key.

Building from source: run `mvn package`, or use the GitHub Actions workflow.

## 3. Folders
```
plugins/TouchPack/
  config.yml  lang.yml  items.yml  blocks.yml  hud.yml
  textures/item/  textures/block/  textures/hud/
  models/
  pack/setting.yml  pack/icon/  pack/font/
  output/TouchPack.zip
```
File names: lowercase letters, numbers and `_` only. YAML uses spaces, never tabs.

## 4. Commands
Alias: `/tpack`. Permission: `touchpack.admin` (default: op).

| Command | Action | Uploads |
|---|---|---|
| `/tpack reload` or `reload all` | everything | yes |
| `/tpack reload pack` | items, blocks, pack | yes |
| `/tpack reload config` | config.yml, lang.yml | no |
| `/tpack reload hud` | hud.yml | no |
| `/tpack reload textures` / `models` | rebuild the pack on the server | no |
| `/tpack give <player> <id> [amount]` | give an item or block | |
| `/tpack status` | entries and pack link | |
| `/tpack migrate <oraxen\|mythichud>` | see section 10 | |

## 5. Items (items.yml)
```yaml
ruby_sword:
  name: "&cRuby Sword"
  material: DIAMOND_SWORD      # decides the behaviour
  texture: "textures/item/ruby_sword"   # optional
  model: false                 # optional
```
- Default texture: `textures/item/<id>.png`. A placeholder is created if missing.
- `texture` and `model` accept a folder (the id is used as file name) or a file path.
- In other plugins use item model `touchpack:<id>`, for ExecutableItems: `itemModel: "touchpack:ruby_sword"`.

### JSON models
Save as `models/<id>.json` or point to it with `model:`.
2D item:
```json
{"parent":"minecraft:item/handheld","textures":{"layer0":"touchpack:item/ruby_sword"}}
```
Blockbench models (Java Block/Item): change the texture paths to `touchpack:item/<name>`.

## 6. Blocks (blocks.yml)
```yaml
ruby_ore:
  name: "&cRuby Ore"
  slot: 1          # unique 1-100, never change it after placing blocks
  tool: PICKAXE    # or "" for any
  drop: ruby       # touchpack id or vanilla material
```
Texture: `textures/block/<id>.png`. Custom block models use `touchpack:block/<name>`.

## 7. HUD (hud.yml)
### General
| Key | Meaning |
|---|---|
| `enabled` | false = vanilla HUD |
| `mode` | `bossbar` or `actionbar` |
| `bossbar-color` | color made invisible in bossbar mode |
| `hide-vanilla.exp` / `level` | hide the vanilla experience bar / level number |

### Position
- `position.x`: from the screen center (minus = left).
- `position.y`: from the screen bottom (bigger = higher). Max 300 (bossbar) or 73 (actionbar).
- `icon-position` and `text-position`: moved from `position` (x right, y up). Without `text-position.x` the text is centered.

Changing y, pictures, icons or adding bars needs `/tpack reload pack`.

### Bar
```yaml
bars:
  health:
    effects:
      poison: {textures-bar: "hud/poison.png", textures-icon: "hud/poison_icon.png"}
      wither: {textures-bar: "hud/wither.png", textures-icon: "hud/wither_icon.png"}
      frozen: {textures-bar: "hud/frozen.png", textures-icon: "hud/frozen_icon.png"}
    textures-bar: "hud/health.png"
    textures-icon: "hud/health_icon.png"
    position: {x: -91, y: 59}
    icon-position: {x: -11, y: 0}
    textures-condition: false
    text: "&fHealth {v}/{m}"
    text-position: {y: 0}
    text-condition: false
```
- `food` supports the `hunger` effect the same way.
- Bar picture: the full bar, max 256x18. Icons: max height 18.
- Automatic names: `health`, `mana`, `food`, `mount`, `air`, `armor`, `absorb`.

### Your own bar and text
```yaml
  xp:
    textures-bar: "hud/xp.png"
    position: {x: -40, y: 31}
    value: "%player_exp%"   # 0 to 1
    max: "1"                # value of a full bar
    text: "&aLevel %player_level%"
  info:
    textures-bar: false
    textures-icon: "hud/info_icon.png"
    position: {x: 100, y: 20}
    icon-position: false
    text: "{icon} &b%player_name%"
    text-position: {x: 0, y: 0}
```

### Conditions
`false` = always shown. Otherwise a placeholder returning `yes`, `true` or `1`, or a comparison with spaces: `"%player_level% >= 10"` (`== != >= <= > <`).

### PlaceholderAPI
Missing expansions are downloaded with PlaceholderAPI eCloud and listed in `papi-expansion`.

## 8. Font and pack info
- `pack/font/`: `default.json`, `ascii.png`, `accented.png`, `nonlatin_european.png`. Editing `ascii.png` changes chat, menus and HUD text.
- `pack/setting.yml`: `description`, `icon`, `font` (`default`, `small`, `custom`).
- Players must keep "Force Unicode Font" off.

## 9. Resource pack sending (config.yml)
```yaml
pack:
  send: JOIN        # or PREJOIN
  required: false
  action: kick      # kick, ban, tempban, command (only when declined)
  ban-duration: 1h
  command: "kick {player}"
  timeout: 60
```
`lang.yml` holds every message and the prefix.

## 10. Migration
Back up first. Keep the old `plugins/Oraxen` and `plugins/MythicHud` folders, remove their jars.
```
/tpack migrate oraxen
/tpack migrate mythichud
/tpack reload
```
- Oraxen: names, materials, textures, models and block drops. Not furniture, mechanics, recipes, placed blocks or inventory items.
- MythicHud: pictures only (`textures/hud/mythichud/`).
- Only move assets you are allowed to use.

## 11. Limits and troubleshooting
| Problem | Check |
|---|---|
| Purple/black items, boxes in the HUD | pack not loaded, run `/tpack status` |
| Block changes appearance | `disable-noteblock-updates` |
| HUD overwritten (actionbar mode) | disable other action bar messages |
| HUD broken (bossbar mode) | other core shader packs, try `mode: actionbar` |

Only 1.21.11 clients get the pack and HUD. Bedrock players are skipped (needs Floodgate to detect).
