## Introduction

Welcome to the 8thAxis-AOT wiki!

This wiki is created to organise AoT development.

## Commands

Most commands con the server will either start with `/aot command` for player facing onces, and others will be run alone. The minecraft:execute  
command may also be used for the purpose of triggering the command at a certain event such as spawning a rock elsewhere besides the player, or  
spawning a titan offset from a given location

- `()` Optional command argument
- `<>` Mandatory command argument

Note some player facing commands will require either OP or `aot.moderation` to specify players other than self

### Player Commands

| Command                | Description                                                                          | Permission  |
| ---------------------  | ------------------------------------------------------------------------------------ | ----------  |
| /shift (form) (player) | Shift self/other player to selected or given titan form                              | aot.enabled |
| /deshift (player)      | Deshift self/other player                                                            | aot.enabled |
| /tks (player)          | Show titan kill stats of self/other player                                           | aot.enabled |
| /toptks                | Show players with top tks total stat                                                 | aot.enabled |
| /setform               | List your own titan forms and select shift form when shift is used with no arguments | aot.enabled |
| /writetks (player)     | Export tks stats to held blank writable book of self/other player                    | aot.enabled |

### Staff Commands

| Command                                        | Description                                                             | Permission         |
| ---------------------------------------------- | ----------------------------------------------------------------------- | ------------------ |
| /aot help                                      | Show list of commands                                                   | None               |
| /aot reload                                    | Reload plugin configuration                                             | server.maintenance |
| /aot giveitem \<id\> \<player\>                | Give specified player a plugin item                                     | server.maintenance |
| /aot getitem \<id\>                            | Get a plugin item                                                       | server.maintenance |
| /aot giveform \<type\> \<player\>              | Grants player shifter form                                              | server.maintenance |
| /aot removeform \<type\> \<player\>            | Remove player's shifter form                                            | server.maintenance |
| /aot spawntitan (type) (location) (world)      | Spawn titan                                                             | aot.spawntitan     |
| /aot refillgas \<player\>                      | Refill other/other player's gas tanks                                   | server.maintenance |
| /aot killalltitans                             | Kill all loaded titans on server                                        | server.maintenance |
| /aot firearm \<add\> \<modifier\>              | Allow held firearm to damage titans with given damage modifier          | server.maintenance |
| /aot firearm <remove>                          | Remove held firearm from damaging titans                                | server.maintenance |
| /aot migratedata \<password\> \<type\> \<from\> \<to\> | Migrate plugin storage to or from SQL                                   | Console Only       |
| /aot customizevariant                          | Customize variant form with shifting/mutation points                    | aot.progression    |
| /aot test rock \<size\> (block)                | Simulate rock throw from player, or at given location                   | server.maintenance |
| /aot shiftingpoints set \<player\> \<value\>   | Modify player's unallocated shifting/mutation points to spend           | server.maintenance |
| /aot shiftingpoints add \<player\> \<value\>   | Modify player's unallocated shifting/mutation points to spend           | server.maintenance |
| /aot resetshiftingtree \<player\> \<refund\>   | Reset all unlocked variant customization and or refund allocated points | server.maintenance |
