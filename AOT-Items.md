# AOT Items

## Introduction

From 1.21+ the AOT plugin will read/store data from the `PersistentDataContainer` on an ItemStack (item).
Items that interact with the AOT plugin are refered to as `AOTItems` as that is the Class name in the Java-Plugin

AOTItems are constructed by parsing configurations inside the `AOT/Items` directory.
AOTItems are bound to an `AOT-ItemType`, this type is a flag to determine what the item can be used for.

To provide an example of the data thats put on the `PersistentDataContainer`, lets look into the AOT-ItemTypes.
To make an `AOTItem` register as an `AOTItem` it needs the `NamespacedKey` for the AOT-ItemType.
This is a hard-coded string, and looks like this: `aot:aot-item-type: {type}`. In this example `aot:` is the Namespace, the plugin ID. And the `aot-item-type`, is the key to the value we either want to store, or fetch.

For the AOT plugin to read the item, it needs this data on the item.
In the column `AOTItemType` in the table below, the valid keys are named with the behavior the plugin allows for it.

| AOTItemType  | Behavior |
| ------------- | ------------- |
| kenn  | Activates 3DMG, Attempts to hit titan  |
| hilt  | Activates 3DMG, Used in crafting-window  |
| blade  | Used in crafting-window  |
| tank  | Stores fuel  |
| gear  | None  |
| flare-gun  | Shoots flares  |
| modifier  | Drag to an item to apply stats  |
| ability  | Titan-Ability items  |

To sum up the introduction:
If the `PersistentDataContainer` has this `NamespacedKey`: `aot:aot-item-type: kenn` it will be registered as a usable Kenn in the AOT plugin.

# Configuring items

As mentioned in the Introduction, items can be completly constructed/configured through config.
Its important to note that the items (except Kenns, see Kenns) are all build/read using the same logic. Attributes can be applied on items that *should* not have them. However if the `ItemType` does not matches the (Gas on a Hilt), it does not count.


Current ConfigKeys that can be used when creating AOTItems via Config:

 | ConfigKey  | Intented ItemType | Behavior | DataType |
| ------------- | ------------- | ------------- | ------------- |
| name  | All  | Item display-name | String (MiniMessage) |
| type  | All | AOT-ItemType from the table above | String |
| lore  | All | Lore on the item, stats excluced | StringList (MiniMessage) |
| lore-format  | All | Formatted lore from Config (Stats) | String |
| custom-model-data  | All  | Apply model | Integer | 
| durability  | Blade | Custom durability | String format "current;max" -> "100;200" |
| gas  | Tank | Gas values | String format "current;max" -> "100;200" |
| infinite-gas  | Tank | Apply infinite gas | Boolean |
| reel-speed  | Hilt | Increases reeling-speed on gear | Double |
| gear-sensitivity  | Hilt | Increases push factor when reeling pressing wasd | Double | 
| cooldown  | Ability, Flare-Gun  | How long the cooldown lasts in seconds | Integer | 
| skullTexture  | Ability  | Which skulltexture an abilityhead has | String -> See default for reference |
| ability  | Ability  | Ability-id on the ability to which ability gets triggered | String | 
| flareColor  | Flare-gun  | Starting color of the flare-gun | String | 
| blade-lenght  | Blade | Multiplier on the hitbox range of titans | Double | 
| blade-name  | Kenn | Deprecated (I think) | String (MinimMssage) | 
| stattrack  | Hilt, Modifier | Allows Hilts to track Titan-Kils, specified number -> starting value | Integer | 
| skin  | Modifier  | Custom-model-data number applied on resulting item when applying | Integer | 
| modifier-type  | Modifier | Which AOT-ItemType it can be applied on | kenn,hilt,tank,gear | 
| material  | Modifier  | Change the material for Modifiers, (Skins) | String (Bukkit Material name) | 
| attack-damage  | Blade  | VanillaAttribute attack-damage | Double |  
| attack-speed  | Hilt | VanillaAttribute Attack-Speed | Double |

## Example Kenn

Lets create an example kenn!
A Kenn is made by combining a `Hilt` with a `Blade`. So to create a Kenn we need to create a Hilt and a Blade.

`AOT/Items/blade.yml`
```YAML
scouts-blade:
  name: "<gray><gradient:#4fed4f:#8aed82>Survey Corps Blade<reset>"
  type: blade 
  lore-format: default
  lore:
    - " "
    - "<color:#c4c4c4>≤ Tempered for Titan flesh ≤"
    - "<italic:false><gray>Sharp, swift, and replaceable."
    - "<italic:false><green>Never dull in purpose."
  durability: 400;400
  titan-damage: 50
  blade-length: 1.2
  attack-damage: 10
```
This blade, when created:
* 400 out of 400 durabillity
* Does 50 damage to titans
* Has a hit range of 1.2
* Does 10 attack damage on players

Now lets create a Hilt that the blade can be added to:

`AOT/Items/hilt.yml`
```YAML
scouts-hilt:
  name: "<gray><gradient:#4fed4f:#8aed82>Survey Corps Hilt<reset>"
  type: hilt
  lore-format: default
  lore:
    - " "
    - "<color:#c4c4c4>≤ Fitted for swift engagement ≤"
    - "<italic:false><gray>Reliable under stress."
    - "<italic:false><green>For those who scout the unknown."
  stattrack: 0
  gear-sensitivity: 1.5
  reel-speed: 1.5
  attack-speed: 1.2
```
This hilt, when created:
* Stattrack counter with the value 0
* Gear-sensitivity with 1.5
* Reel-Speed of 1.5
* Attack-Speed of 1.2


`AOT/Items/kenn.yml`
```YAML
scouts-kenn:
  hilt: scouts-hilt
  blade: scouts-blade
```

This Kenn is a combination of the earlier constructed Hilt and Blade.
The blade stats will be migrated to the Hilt and the blade will be consumed.
The resulting Kenn will have the following stats:

KennStats:
 Blade:
 * 400 out of 400 durabillity
 * Does 50 damage to titans
 * Has a hit range of 1.2
 * Does 10 attack damage on players
 Hilt:
 * Stattrack counter with the value 0
 * Gear-sensitivity with 1.5
 * Reel-Speed of 1.5
 * Attack-Speed of 1.2

When the Kenn breaks, the blade stats get removed, and the Hilt stats remain.


