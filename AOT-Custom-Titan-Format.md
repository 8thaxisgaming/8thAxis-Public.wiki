# Custom Titans

Custom titans are defined in text in the plugin's data folder. These allow the stats of a titan to be customized, for it to manifest as a MythicMob, to have normal titan abilities to use, or have spawning rules. These are defined in the file `npcforms.yml`, and while the server is running the command `/reloadtitanconfig` can be used to update changes for spawning these in-game. The example below goes over the format and a number of the default values. The mythicmob, spawning, and abilities blocks are optional, and so are all the stats. If not set they will use default values.

The display name of a titan will use the format of Adventure API's mini message found here (https://docs.advntr.dev/minimessage/format.html). This will involve tags such as `<red></red>`, `<#00ff00></#00ff00>`, or `<bold></bold>` among other tags. Writing a tag with no closing one will have that tag affect the text to the end

```[yml]
titantest:
  # Displayname above head and how it will appear in TKS with players who kill it
  display: <red>MythicMob Titan Test
  health: 180
  armor: 35
  speed: 0.65
  # Chance per tick to grab a player when conditions are met
  grabFrequency: 0.4
  grabRange: 2.2
  reward: 100
  # Range titan can track entities in line of site, or to lose them past this
  entityRange: 40
  targetShifters: false
  # Punch damage against other titans. Will only take effect if targetShifters is enabled
  punchDmg: 25
  # Volatile feature: Will turn a spawned titan into a mythicmob causing the mythicmobs skills block to trigger on the entity. 
  # Titan stats here and AOT titan stats will take precedence over mythicmobs defined stats
  mythicmobs:
    enabled: true
    id: titantest
  # AOT abilities triggered (<Ability>: <Probability on trigger [0.0 - 1.0]>)
  abilities:
    ABILITY_Armorup: 0.3
  spawning:
    max: 5
    probability: 0.01
    regions:
    - WorldGuardRegionName1
    - WorldGuardRegionName2
```

## Abilities
Below is a list of abilities that can be used with a custom titan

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