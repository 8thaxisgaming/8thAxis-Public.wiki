## AOT Weapon Mechanics Integration

### Introduction

The AOT plugin utilizes the Weapon Mechanics plugin for the use of ranged weapons, being able to damage Titans' armor, and kill them.
Thunder spears will be the main example of the integration of this plugin, as they are the primary use and purpose of these plugins working together.

#### YAML File formatting

Settings creator for Weapon Mechanics items is all done in the config files for the plugin and not in the AOT plugin files.
The addition of the AOT integration in the weapon's config file can be done anywhere in the file as long as it is formatted correctly.
You will need to edit an existing YAML file or create a new one, or even a folder for the new one in the file path:  
/ plugins / WeaponMechanics / weapons /

``` [yml]
# Adding the AOT section to a weapon's settings enables the AOT settings.
  AOT:
# Type can either be kenn or hilt, this setting's value should be kept in lower case.
# kenn type means that the weapon will be able to deal melee damage to titans
# hilt type means that 3DMG is still active, but melee damage won't be possible towards titans
    Type: hilt
# The set reeling speed of the weapon
    Reel-Speed: 1
# The multiplier of the gear sensitivity for additional movement. (W A S D / SPACE)
    Gear-Sensitivity: 0.5
# Ranged-Damage is the titan damage dealt by the projectile
    Ranged-Damage: 5.0
# Titan-Damage is the titan damage dealt by the melee
    Titan-Damage: 5.0

```

#### Known Issues:

Killing a titan via a Weapon Mechanics weapon does not add it to the player's TKS
