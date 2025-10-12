## NOTICE

The AOT plugin has been moved on to the Beton Quest plugin as of October 2025, in Minecraft version 1.21.8. Quest Creator was last used for version 1.20.2, and will no longer be supported unless further decisions are made.

## AOT QuestCreator integration

### Introduction

To create quests for AOT based gameplay, such as titan killing, has a bridge been made between these two plugins.

The AOT plugin allows this list to be registrered by QuestCreator (5th June 2024):

Counting Titankills for all titans or specified titans by name.
Quest beginning conditions based on TKS or all time top streak.

### AOT Titan Killing Quest

The Object type to track titan kills is `PLAYER_TITAN_KILL`.

Example for counting all titan kills:
```  1:
        type: PLAYER_TITAN_KILL
        objective_detail: 'Kill 250 Titans &7({objective_progression}/250)'
        objective_detail_verbose: 'Kill 250 Titans &7({objective_progression}/250)'
        goto: BRANCH shig_mat_lootpool
        goal: 250
        complete_notify:
          title: '&a&lQuest Complete!'
          title_subtitle: '&9Patrol: Advanced'
          sound: UI_TOAST_CHALLENGE_COMPLETE
          sound_volume: 2
        goals:
          0:
            types: GIANT
            goal: 250
```

For counting specific titans you have to make use of the `titan_type:` this method checks which titan to track and count kills from.
An example for specific titan kill quests:
``` 1:
    objects:

      1:
        type: PLAYER_TITAN_KILL
        objective_detail: Kill 10 Cognizant Titans
        objective_detail_verbose: 'Kill 10 Cognizant Titans &7({objective_progression}/10)'
        goto: BRANCH shift_lootpool
        goal: 10
        titan_type: Cognizant Titan
        goals:
          0:
            types: GIANT
            names: '&2Cognizant Titan'
            goal: 10
    starts_at: 1
```
### Using Config/NPC titans as QuestObjects.

When creating a custom titan you have to give a `titan-id`, this is also the same name that is used to spawn the titan in game. To use these titans as quest objects you have to have the `titan-id` & `display-name` being the same.

This is a snippet of a titan config:
```
TitanQuest:
  display: TitanQuest
  health: 100
  armor: 50
```
To use this titan as a quest object you have to use the `titan-id` after the `titan_type`.
See the example:

```
type: PLAYER_TITAN_KILL   
        goal: 10
        titan_type: TitanQuest
        goals:
          0:
            types: GIANT
            names: `This does not have to be the same name from what I tested but I advise putting the same name here`
            goal: 10
```

### AOT Quest starting conditions with AOT placeholders

To start with a quest you can add a `condition` this is a simple method of checking if the player is supposed to have acces to the quest.
The AOT plugin has a couple `placeholders` which can be applied to check if the player has the permission to start with the quest.

Example of a TKS Quest:
```conditions_start_restriction:
  conditions:
    - type: LOGIC
      logic: '%aot_tks% > 199999'
```

This quest can only start when the player TKS is greater then 199999, so only will activate when the player has a TKS of 200k or higher.
The current placeholders supplied by the AOT plugins are `%aot_tks%`, `%aot_streak%` and `%aot_shifting_points%`. 

* tks returns current combined TKS.
* streak returns players highest achieved streak.
* shifting_point returns un-used shifting points

### Future concepts
*In the future we might look into adding more objectives such as `SHIFTER_PLAYER_KILLS`, `SHIFTER_SHIFTER_KILLS`, `PLAYER_SHIFTER_KILLS`, `PLAYER_TITAN_GUN_KILLS`*
