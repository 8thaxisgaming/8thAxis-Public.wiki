### This page is deprecated 1.21+

## Creating a Offhand Kenn

This is quite easy, a normal vanilla shield is a offhand kenn.
However if you want to create a MMOitems offhand kenn, there is a common mistake.

When creating the item you cannot use `CATAGORY SHIELD` any other catagory allows the offhand kenn to work except that one.
However the base item still needs to be a `shield`

***

## Creating a normal Kenn

To create a normal kenn that triggers 3DMG it has to comply with the following conditions:

* The base item is a `diamond_sword`
* The lore of the kenn contains `Form:Full`

An example of a working Kenn created with MMOItems given below:

```[yml]
RECRUIT_KENN:
  base:
    material: DIAMOND_SWORD
    lore:
    - 'Form: Full'
    attack-damage: 5.0
    attack-speed: 1.0
    max-durability: 500.0
```
When the durability of the Kenn goes to 0/0 the `Form:full` changes to `Form:hilt` this means that the Kenn has no blade and therefor does not damage titans.

***