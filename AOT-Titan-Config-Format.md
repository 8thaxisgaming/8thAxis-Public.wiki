# Custom Titans

Custom titans are defined in text in the plugin's data folder. These allow the stats of a titan to be customized, for it to manifest as a MythicMob, to have normal titan abilities to use, or to have spawning rules. These are defined in the file `npcforms.yml`, and while the server is running, the command `/reloadtitanconfig` can be used to update changes for spawning these in-game. The example below goes over the format and several default values. The mythicmob, spawning, and abilities blocks are optional, and so are all the stats. If not set, they will use default values.

The display name of a titan will use the format of Adventure API's mini message found here (https://docs.advntr.dev/minimessage/format.html). This will involve tags such as `<red></red>`, `<#00ff00></#00ff00>`, or `<bold></bold>` among other tags. Writing a tag with no closing one will have that tag affect the text to the end

To create a titan, you will need to have to edit an existing YAML-type file or create a new one in the following path:  
**/ plugins / AOT / Titans /**

# YAML Config Titan Format

```[yml]

# Below is the ID of the titan, used by the command to spawn it in-game.
# Making more than 1 titan with the same ID typically leads to issues.
Default-Titan:
# The display allows you to edit the displayed name of the titan in-game.
  display: "Default-Titan-Example-Purpose"
# The stats section handles options that edit the titan's attributes
  stats:
    health: 100
    armor: 100
    punchDmg: 15
    speed: 0.2
    scale: 1
    grabFrequency: 0.5
    grabRange: 2.5
    biteRange: 0.3
# The settings section handles options usually related to titan behavior.
  settings:
    targetShifters: false
    canGrab: true
    canBite: true
    canTrample: true
    hasai: true
    entityRange: 20
# The abilities section handles the listed titan abilities, as well as the frequency/rate they are used.
# (List of abilities found below)
  abilities:
    Stomp: 0.5
    Jump: 0.5
# The drops section handles the money and item drops of a titan once it's killed.
# The item drops can include items from the plugin: MMOItems (format seen below)
  drops:
    money: 100
    ItemDrop:
      -MMOItems{c=;m=}
      -Minecraft{}
# The MythicMobs section is used for the plugin MythicMobs
  MythicMobs:
    enabled: true
    id: MythicMobSkill
# The spawning section handles the spawning of a titan based on the existing amount, probability, and specific regions.
  spawning:
    max: 1
    probability: 1
    regions:
      - Region1
      - Region2

# This example below is used for a titan that utilizes an entity that isn't the giant.
# (List of usable entities found below)

Default-Zombie:
# entity determines the type of entity that is used for the titan.
# if there is no entity option, the titan will default to giant.
  entity: ZOMBIE
  display: "Default-Zombie-Example-Purpose"
  stats:
    health: 100
    armor: 100
    punchDmg: 15
    speed: 0.2
    scale: 1
    grabFrequency: 0.5
    grabRange: 2.5
    biteRange: 0.3
  settings:
    targetShifters: false
    canGrab: true
    canBite: true
    canTrample: true
    hasai: true
    entityRange: 20
  abilities:
    Stomp: 0.5
    Jump: 0.5
  drops:
    money: 100
    ItemDrop:
      -MMOItems{c=;m=}
      -Minecraft{}
  MythicMobs:
    enabled: true
    id: MythicMobSkill
  spawning:
    max: 1
    probability: 1
    regions:
      - Region1
      - Region2
```

## Entity Types
Below is a list of the types of entities usable for titans. (not including the giant)

> ZOMBIE  
> BABY_ZOMBIE  
> SKELETON  
> CREEPER  
> ENDERMAN  
> HOGLIN  
> IRON_GOLEM  
> PIGLIN  
> VILLAGER  
> WARDEN  

## Abilities
Below is a list of abilities that can be used with a custom titan.

> Rush  
> Jump  
> Roar  
> Stomp  
> Rock  
> Devastate  
> Armorup  
> Stealth  
> BloodLust  
> Heat