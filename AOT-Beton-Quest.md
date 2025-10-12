# AOT Beton Quest Integration

# Introduction

As of Minecraft version 1.21.8, the AOT plugin now uses Beton Quest and will drop support for Quest Creator, which was last used in version 1.20.2.
The AOT plugin utilizes the Beton Quest Plugin for the use of in-game content. The plugin itself has a lot more to it than just AOT integration, which can be found via the following link: https://betonquest.org/RELEASE/Documentation/Overview  
All other commands and quest objective settings will be found on the Beton Quest wiki and will not be covered here.  

## YAML Quest Objective Config Format

The following format for the config file for a quest objective can be found in the path below
*Replace [questnamehere] with the proper name of the quest accordingly.*
/ plugins / BetonQuest / QuestPackages / [questnamehere] / objectives/yml

### Generic Kill Quest

There are many ways to create a quest objective with AOT integration; the simplest to start with is to require the player to kill any titan type.
Seen below is an objective that requires the player to kill 10 total titans.

``` [yml]

objectives:
  TitanKillObjTitans: "titankill 10 notify events:ExampleEvent"

```

### Specific Kill Quest

To create an objective that requires a player to kill a specific type of titan, you will need to specify it by adding the "titan: " attribute to the objective.
The example below requires the player to kill 10 abnormal titans.
When specifying a titan, it's not the ID that is used but the display name of the titan.
All coloring, spaces, or other text styles like bold or italics will be ignored.
A titan that may be called "&cAbnormal Titan" will register as "AbnormalTitan" in the quest objective. (Capitalization is still required)

``` [yml]

objectives:
  TitanKillObjAbnormal: "titankill 10 titan:AbnormalTitan notify events:ExampleEvent"

```

### Shifter Kill Quest

The example below requires a player to kill 2 shifters. (Players who are in any titan form)
You are not currently able to specify a specific titan form or player's form to kill.

``` [yml]

objectives:
  TitanKillObjShifters: "shifterkill 2 notify events:ExampleEvent"

```
