# AxisCore Wiki

AxisCore is a *library* plugin; a plugin that has an easy to use API for cross-plugin usage.

The contents of this project holds `Items/Menu's/Economy`, the goal is to have a core-plugin that hosts all the logic for servers were server-implementations only need to have the specific logic to make the server run.

This page is hybrid for configurations and Java implementations.

---

# Economy

Wrapper class for Vault util, balance manager.

<details>
<summary><strong>Economy API</strong></summary>

```java
// Instance access:
AxisCoreAPI.getAPI().getAxisEconomy();

public void giveMoney(Player p, double amount) // Gives money
public void takeMoney(Player p, double amount) // Takes money
public boolean canPay(Player p, double amount) // True if player can pay
public String checkMoney(Player p)             // String of balance
```

</details>

---

# Menu's

Easy to use API for handeling menu's and customisability for click interactions.

## Example (AxisCore main item-menu)

### Creating a menu

Extend `AxisMenu` -> pass in inventory size and (@Nullable) display Component

### Creating an icon

`AxisIcon(AxisItem/ItemStack item, BiConsumer<Player, ClickType> action)`

- Item = visual to menu, takes both AxisItem and ItemStack.
- BiConsumer = clickType where type of click can trigger different behavior + player who clicked to give feedback.

### Adding an icon

`setIcon(int slot, AxisIcon icon)`

- slot -> integer of the slot in the inventory to add icon to
- icon -> icon to add to the inventory

<details>
<summary><strong>Full Example</strong></summary>

```java
public class MainItemMenu extends AxisMenu {

    //Some variables are from the AxisMenu and therefor not declared in this class.

    private final int page;
    private final List<IItemType> itemTypes;

    public MainItemMenu(int page) {
        super(Rows.SIX, Component.text("Item-Menu", NamedTextColor.AQUA));

        this.page = page;
        this.itemTypes = AxisCoreAPI.getAPI()
                .getAxisItemTypeRegistry()
                .getItemTypeRegistry()
                .values().stream()
                .toList();

        construct();
    }

    private void construct() {

        int start = page * PAGE_AMOUNT;
        int end = Math.min(start + PAGE_AMOUNT, itemTypes.size());

        int slotIndex = 0;

        for (int i = start; i < end; i++) {

            IItemType itemType = itemTypes.get(i);

            int slot = centerCube.get(slotIndex++);

            setIcon(slot, new AxisIcon(itemType.getExample(), (player, clickType) -> {
                if (clickType.isLeftClick()) {
                    new ItemTypeMenu(itemType, 0).open(player);
                }
            }));
        }

        // Next page
        if (end < itemTypes.size()) {
            setIcon(53, new AxisIcon(InfoItems.PAGE(true), (player, clickType) -> {
                if (clickType.isLeftClick()) {
                    new MainItemMenu(page + 1).open(player);
                }
            }));
        }

        // Previous page
        if (page > 0) {
            setIcon(45, new AxisIcon(InfoItems.PAGE(false), (player, clickType) -> {
                if (clickType.isLeftClick()) {
                    new MainItemMenu(page - 1).open(player);
                }
            }));
        }
    }
}
```

</details>

---

# Item's

This part is probbably the most usefull part of this wiki-page.

Considering that items is the largest asset of `AxisCore` there will be quite a bit to add.

## AxisCore Item API

Adding a custom stat or attribute to an item is very easy.

However before we add a stat, we need to know how the pipeline of an AxisItem runs:

```
Keys -> AxisAttTemplate -> AxisAtt<?> -> #apply(AxisItem axisItem)
```

### Example configuration

```yaml
custom-item:
  name: "<white>Custom-Name"
```

> Note that the custom-name of an item is a **Paper/Bukkit** attribute, herefor the item already stores it accordingly on the meta somewhere. Its up to us to store it correctly, and fetch it again.

---

### The respected `AxisAtt<?>` class

<details>
<summary><strong>CustomNameAtt.java</strong></summary>

```java
public class CustomNameAtt extends StringAtt {

    //This class extends StringAtt which is a default Attribute for saving it on the PDC
    //The key is "name" and the value is whats from config see Template below
    public CustomNameAtt(String key, String value) {
        super(key, value);
    }

    @Override
    public void apply(AxisItem axisItem) {
        //Here we apply the value of the config, on the display (Usage of AxisLoreManager for discarding default Italic)
        axisItem.meta.displayName(AxisLoreManager.getLine(getValue()));
    }

    @Override
    public AxisAtt<?> copy() {
        return new CustomNameAtt(getKey(), getValue());
    }
}
```

</details>

---

Now the question is how can we read the attribute from both config and the item when its created?

This is where the `AxisAttTemplate` comes into play.

<details>
<summary><strong>CustomNameTemplate.java</strong></summary>

```java
public class CustomNameTemplate extends AxisAttTemplate {

    //key is the attribute key (config/on-item if pdc) ItemStack for stat-editing *if I ever add it*
    public CustomNameTemplate(String key, @Nullable ItemStack display) {
        super(key, display);
    }

    //Pass in the configuration section of the item in the builder, and return a new CustomNameAtt("config-key", "config-value")
    @Override
    public AxisAtt<?> fromConfig(ConfigurationSection section) {
        return new CustomNameAtt(getKey(), section.getString(getKey()));
    }

    //Reading the Stat from the ItemStack on the correct stored place, no more double storing of data
    @Override
    public AxisAtt<?> fromAxisItem(AxisItem axisItem) {

        Component component = axisItem.meta.customName();

        if (component == null) {
            return null;
        }

        String value = AxisCoreAPI.getMessage().serialize(component);
        return new CustomNameAtt(getKey(), value);
    }
}
```

</details>

---

Right, so now we have an attribute, and an template on how to read it from config and the live-item.

The only thing left is to add it to the AxisAttRegistry, and then the pipeline of AxisCore will do the rest.

> **Note:** This part **MUST** be onLoad() of the server, otherwise item-parsing will ignore the keys as the items are constructed before the dependency is loaded in.

<details>
<summary><strong>Registration</strong></summary>

```java
//This is the config key for the item -> never change after implementation.
public static final String NAME = "name";

//Get the AttributeRegistry (Should maybe rename since its templates...)
AxisAttRegistry registry = AxisCoreAPI.getAPI().getAxisAttRegistry();
registry.register(NAME, new CustomNameTemplate(NAME, null));
```

</details>

And thats it, the Plugin now understands the stat and will use it as if its part of the default attributes.

---

# Configurating Items

Items in AxisCore are entirely configuration-driven.

Each item belongs to an **ItemType**, and is stored inside the corresponding
`{item-type}.yml` file in the plugin folder. Every top-level key inside that file represents a unique item.

For example:

```yaml
iron-sword:
  name: "<white>Iron Sword"
  material: IRON_SWORD
```

Here, `iron-sword` is the **item id** used internally throughout the plugin.

---

# Default Item Keys

The following keys are supported by AxisCore out of the box.

```yaml
# item-id
item-example:
  name: "<white>Custom-name"         # MiniMessage formatted display name
  material: STONE                    # Bukkit Material enum (Default: STONE)

  tier: {tier-id}                    # Tier from tier.yml

  lore-template: {config-id}         # Layout from lore-format.yml
  lore-page: 0                       # Internal page index (Default: 0)

  tooltip-style: {namespace:file}    # Tooltip background texture

  durability: "0;500"                # current;max durability
  max-stacksize: 8                   # Maximum stack size

  custom-model-data: 2.0

  unbreakable: true
  disable-death-drop: true

  cooldown: 5.0                      # Cooldown in seconds

  enchantments:
    sharpness: 5
    efficiency: 5

  attributes:
    attack_damage:
      amount: 20.0
      operation: ADD_NUMBER
      slot: ANY

    attack_speed:
      amount: 1.6
      operation: ADD_NUMBER
      slot: ANY

  food:
    nutrition: 4
    saturation: 6.0
    can-always-eat: true

  lore:
    - "<white>This is a lore line"
    - "<white>This is a second lore line"
```

---

## Default Key Reference

| Key | Description |
|------|-------------|
| `name` | MiniMessage display name. |
| `material` | Bukkit `Material` enum. |
| `tier` | References an entry inside `tier.yml`. |
| `lore-template` | References a layout inside `lore-format.yml`. |
| `lore-page` | Page index for rendering lore. Usually leave at `0`. |
| `tooltip-style` | Vanilla tooltip background (`namespace:file`). |
| `durability` | Stored as `"current;maximum"`. |
| `max-stacksize` | Maximum amount per stack. |
| `custom-model-data` | CustomModelData value. |
| `unbreakable` | Makes the item unbreakable. |
| `disable-death-drop` | Prevents dropping on death. |
| `cooldown` | Cooldown in seconds used by abilities. |
| `enchantments` | Bukkit enchantments. |
| `attributes` | Vanilla AttributeModifiers. |
| `food` | Food component values. |
| `lore` | Custom lore lines appended to the item. |

---

# Skin ItemType

The `skin` ItemType adds two additional configuration keys.

```yaml
hardend-skin:
  skin: hardend-skin
  skin-type: kenn
```

| Key | Description |
|------|-------------|
| `skin` | References the skin id that will be stored on the applied item. Usually the item's own id. |
| `skin-type` | Defines which ItemType this skin can be applied to. |

---

# AOT Item Keys

The Attack on Titan implementation introduces additional custom attributes.

```yaml
titan-damage: 5.0
reel-speed: 2.0
gear-sensitivity: 1.0
stat-track: 1

blade-id: blade-example
blade-length: 1.0

titan-bullet: 5.0

gas: "500;500"
gas-single: 100

gas-reducer: 0.5
infinite-gas: true

evade-grab: 5.0

serum-type: "Brawler"

flare-color: red
```

| Key | Description |
|------|-------------|
| `titan-damage` | Damage dealt to Titans. |
| `reel-speed` | ODM reel speed multiplier. |
| `gear-sensitivity` | WASD steering sensitivity. |
| `stat-track` | Tracks Titan kills on the item. |
| `blade-id` | Blade configuration id used by the weapon. |
| `blade-length` | Reach multiplier for Titan hitboxes. |
| `titan-bullet` | Ranged Titan damage (WIP). |
| `gas` | Current and maximum gas (`current;max`). |
| `gas-single` | Gas refill amount (WIP). |
| `gas-reducer` | Reduces gas consumption while equipped (WIP). |
| `infinite-gas` | Disables gas consumption. |
| `evade-grab` | Chance to avoid Titan grabs (WIP). |
| `serum-type` | Serum identifier. |
| `flare-color` | Equipped flare colour. |

---

# Item Tiers

Item tiers are configured inside `tier.yml`.

```yaml
trash: "<dark_gray>Trash</dark_gray>"
common: "<gray>Common</gray>"
rare: "<aqua>Rare</aqua>"
epic: "<dark_purple>Epic</dark_purple>"
legendary: "<gold>Legendary</gold>"
mythic: "<gradient:#bf5eff:#2ef8ff><b>Mythic</b></gradient>"
```

The configuration key becomes the tier id used by:

```yaml
tier: mythic
```

---

# Item Types

All ItemTypes are registered inside `item-types.yml`.

Each ItemType automatically maps to a configuration file with the same name.

Example:

```yaml
kenn:
  display: "<gold>Kenn"
  base:
    material: DIAMOND_SWORD

tank:
  display: "<gray>Tank"
  base:
    material: BLAZE_POWDER

titan-ability:
  display: "<green>Titan Abilities"
  base:
    material: PAPER
```

And create the following files, if missing:

```
items/
 ├── kenn.yml
 ├── tank.yml
 └── titan-ability.yml
```

The `base` section defines the default ItemStack used as the display in the menu.

---

# Lore Templates

Lore layouts are configured inside `lore-format.yml`.

A lore template controls **where** attributes appear and **how** they are rendered.

Pages can be switched in-game by hovering the item and pressing **F**.

Example:

```yaml
default:
  layout:
    page-1:
      - tier
      - <blank>
      - stat-track
      - custom-model-data
      - <blank>
      - blade-id
      - blade-length
      - titan-damage
      - <blank>
      - attributes
      - <blank>
      - food
      - <blank>
      - serum-id
      - flare-color
      - <blank>
      - item-ability
      - <blank>
      - skin
      - enchantments
      - durability
      - <blank>

    page-2:
      - <blank>
      - lore

  lines:
    food: "<gray>{component}: <white>{value}"
    enchantments: "<gray>{enchant}: <white>{value}"
    attributes: "<gray>{attribute}: <yellow>{operation}{value}"
    tier: "<gold>{value}"
    custom-model-data: "<dark_gray>CMD: <gray>{value}"
    durability: "<gray>Durability <white>{cur}<gray>/<white>{max}"
    titan-damage: "<gray>Titan damage: {value}"
    blade-id: "<gray>Equipped blade: {value}"
    blade-length: "<gray>Blade-Length: {value}"
    skin: "<gray>Skin: {value}"
    stat-track: "<aqua>Kills: {value}"
    serum-id: "<gray>Serum-id: {value}"
    flare-color: "<gray>Equipped flare: {value}"
    item-ability: "<white>Shift+F to use: {value}"
```

### Layout

The `layout` section determines the order in which attributes are rendered.

Every entry references an attribute key registered inside the `AxisAttRegistry`.

Special values:

- `<blank>` — Inserts an empty line.
- `lore` — Renders the item's configured lore.
- Any other value — Renders the matching attribute.

---

# Item Abilities

Item abilities are registered inside `item-abilities.yml`.

Each ability references the plugin responsible for executing it.

```yaml
throw-kenn:
  namespace: "aot"
  display: "<yellow>ThrowBlade"
  ability: "throw-blade"

heal:
  namespace: "mythic"
  display: "<yellow>Heal 4 hearts"
  ability: "mythic-skill-heal"

blade-frenzy:
  namespace: "aot"
  display: "<green>Levi-Mode"
  ability: "blade-frenzy"
```

| Key | Description |
|------|-------------|
| `namespace` | Plugin responsible for handling the ability. |
| `display` | Displayed on the item's lore. |
| `ability` | Internal ability identifier passed to the target plugin. |