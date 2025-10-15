# AOT Beton Quest Integration

# Introduction

As of Minecraft version 1.21.8, the AOT plugin now uses the Beton Quest plugin and is dropping support for the Quest Creator plugin, which was last used in version 1.20.2.
The AOT plugin utilizes the Beton Quest Plugin for the use of in-game content. The plugin itself has a lot more to it than just AOT integration, which can be found via the following link:  
**Beton Quest Plugin Wiki:** https://betonquest.org/RELEASE/Documentation/Overview  
All other commands and quest objective settings will be found on the Beton Quest wiki and will not be covered here.  

# YAML Quest Objective Config Format

The following format for the config file for a quest objective can be found in the path below.  
*Replace [questnamehere] with the proper name of your quest accordingly.*  
**/ plugins / BetonQuest / QuestPackages / [questnamehere] / objectives.yml**

## Quest Objective Overview

There are many ways to create a quest objective with AOT integration; the simplest to start with is to require the player to kill any titan type.
Many different objective types and variables can be specified, which can allow you to make all sorts of different quest types.
All of which will be briefly specified below and will be expanded on further down the page.

- `titankill [amount] titan:[name,name,name]`  

- `shifterkill [amount] titan:[name,name,name]`  

- `eyeslicer [amount] titan:[name,name,name]`  

- `kneeslicer [amount] titan:[name,name,name]`  

- `shiftertitankill [amount] titan:[name,name,name]`  

- `shiftershifterkill [amount] titan:[name,name,name]`  

- `hookland [block type] [amount] [right] [left]`  

- `hookrelease [amount] [right] [left]`  

- `grabsavior [amount] titan:[name,name,name]`  


### Generic Kill

Seen below is an objective that requires the player to kill 10 total titans.

``` [yml]

objectives:
  TitanKillObjTitans: "titankill 10 notify events:ExampleEvent"

```

To create an objective that requires a player to kill a specific type of titan, you will need to specify it by adding the "titan: " attribute to the objective. To specify several titans you want to count towards the objective, you must separate the titan names with a comma. When no titan is specified, the quest will count any titan killed towards the objective goal.
When specifying a titan, it's not the ID that is used but the display name of the titan.
All coloring, spaces, or other text styles like bold or italics will be ignored.
A titan that may be called "&cAbnormal Titan" will register as "AbnormalTitan" in the quest objective. (Capitalization is still required)  

The examples below specify how you can require a specific type and multiple specific types.    
The "titankill" objective is formatted as `ExampleObj: "titankill [amount] titan:[name,name,name]"`  

``` [yml]

objectives:
  TitanKillObjAbnormal: "titankill 10 titan:AbnormalTitan notify events:ExampleEvent"
  TitanKillObjAbnormal: "titankill 10 titan:AbnormalTitan,AberrantTitan,CognizantTitan notify events:ExampleEvent"

```

### Shifter Kill

The example below requires a player to kill 1 Shifter. (Players who are in any titan form)
Additionally, you can specify a titan form that the player is required to kill.
You are not currently able to specify a shifted player to kill.  
The "shifterkill" objective is formatted as `ExampleObj: "shifterkill [amount] titan:[name,name,name]"`  

``` [yml]

objectives:
  TitanKillObjShifters: "shifterkill 1 notify events:ExampleEvent"
  TitanKillObjShifters: "shifterkill 1 titan:Infiltrator,Fortifier notify events:ExampleEvent"

```

### Titan Eye Slice

Cutting a certain part of a titan can also be able to be defined as a quest objective.
The example below requires the player to slice any titan's eyes 5 times.
You are not able to specify a specific titan type for this objective.  
The "eyeslicer" objective is formatted as `ExampleObj: "eyeslicer [amount] titan:[name,name,name]"`  

``` [yml]

objectives:
  TitanSlicingEyes: "eyeslicer 5 notify events:ExampleEvent"

```

### Titan Knee Slice

The example below requires the player to slice any titan's knees 5 times.
You are not able to specify a specific titan type for this objective.  
The "kneeslicer" objective is formatted as `ExampleObj: "kneeslicer [amount] titan:[name,name,name]"`  

``` [yml]

objectives:
  TitanSlicingKnees: "kneeslicer 5 notify events:ExampleEvent"

```

### Killing Titans as a Shifter

An objective for needing to kill Titans and even Shifters can be defined in a quest objective as well.
The example below requires a player to kill 5 NPC titans as a Shifter.  
The "shiftertitankill" objective is formatted as `ExampleObj: "shiftertitankill [amount] titan:[name,name,name]"` 

``` [yml]

objectives:
  killTitansAsShifter: "shiftertitankill 5 notify events:ExampleEvent"

```

### Killing Shifters as a Shifter

The example below requires a player to kill 1 Shifter as a Shifter.  
The "shiftershifterkill" objective is formatted as `ExampleObj: "shiftershifterkill [amount] titan:[name,name,name]"` 

``` [yml]

objectives:
  killShiftersAsShifter: "shiftershifterkill 1 notify events:ExampleEvent"

```

### 3DMG hooking block type

Hooking and unhooking a block can be specified in a quest objective as well.
The hookland objective requires you to specify a block, as well as specifying which hooks, or if both, count towards the objective goal.
Right means only the right hook will count; the same goes for left. Specifying both hooks requires the player to hook a block with both hooks at once.
The example below would require a player to hook a dirt block 5 times with their 3DMG gear.  
The "hookland" objective is formatted as `ExampleObj: "hookland [block type] [amount] [right] [left]"` 
 
``` [yml]

objectives:
  3DMGHook: "hookland DIRT 5 right notify events:ExampleEvent"

```

### 3DMG Unhooking

Just like the hookland objective, hookrelease requires you to specify which hooks with 3DMG will count towards the goal.
The example below would require a player to unhook 5 times with their 3DMG gear.  
The "hookrelease" objective is formatted as `ExampleObj: "hookrelease [amount] [right] [left]"`  

``` [yml]

objectives:
  3DMGUnhook: "hookrelease 5 right notify events:ExampleEvent"

```

### Grab Saving

The example below requires a player to save 10 players from a Titan's grasp before they die.  
The "grabsavior" objective is formatted as `ExampleObj: "grabsavior [amount] titan:[name,name,name]"`  

``` [yml]

objectives:
  SavingPlayers: "grabsavior 10 notify events:ExampleEvent"

```
