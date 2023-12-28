## Standard 3DMG

To create a custom 3DMG gass tank, the item needs to comply with the following conditions:

* Base item is `blaze_powder`
* The item-lore tags `capacity: <max.gas.value>` and `gas: <current.gas.value>`

Here is an example of a working custom 3DMG item created with the MMOitems plugin:

```[yml]Custom-3DMG:
  base:
    material: BLAZE_POWDER
    name: 'Custom-3DMG'
    lore:
    - '&7gas: 500'
    - '&7capacity: 500'
```

***

## Reel Speed

To adjust the reel speed of the 3DMG gear the item, being gear or Kenn, needs a custom NBT tag. This NBT tag is a number that represents a percentage increase of speed. So, `1.0 = normal` 3DMG speed, `2.0 means a 100%` speed increase. Reducing the speed and making a slower 3DMG variant is also possible.

Can be changed be adding the nbt tag 'GearSpeedModifier' with a double value as the multiplier. For example with the plugin Denizen installed this could be manually set with the script `/ex inventory adjust slot:<player.held_item_slot> raw_nbt:[GearSpeedModifier=double:<value>]` while holding the item

***

## Refiling gass

There are a couple ways of refilling gas tanks. They are listed below with a couple notes.

* place a sign and add on the first line `#REFILLGAS` this changes the sign to a right-click refill sign. Tank data is saved to the block's nbt data
* The command `/refillgas` or `/refillgas {Targeted Player}` these can be used in QC/Mythic mob configurations.