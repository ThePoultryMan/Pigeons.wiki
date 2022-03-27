_Introduced in version 1.3.0_

## Special Drops

The special drop for each pigeon type can be configured. The default values can be found [here](#default-config).

### Values

* **item** - The item that the pigeon type will drop.
* **count** - The amount of items that will be dropped.

<details>
<summary>Code Example</summary>

<br>

_count_ needs to be a number without decimals, and it shouldn't have quotes around it.

```json
"pigeon_type_in_snake_case": {
  "item": "modid:item_name",
  "count": "A number above 0"
}
```

</details>

## Drop Chances

The chances that the pigeon will drop and item, or a special item. The default values can be found [here](#default-config).

### Values

* **dropChanceDay** - The chance that a pigeon will drop an item during the day.
* **dropChanceNight** - The chance that a pigeon will drop an item during the night.
* **specialDropChance** - The chance that a pigeon will drop their special drop as specified by the config. First it is decided whether a pigeon will drop an item with the values above, then the **specialDropChance** is used to determine if it will be the special item.

<details>
<summary>Code Example</summary>

<br>

All the values below need to be a number without decimals, and they shouldn't have quotes around them.

```json
"dropChanceDay": "A number above 0",
"dropChanceNight": "A number above 0",
"specialDropChance": "A number above 2. If set to anything below 2, it will default to 2"
```

</details>

## Default Config

```json
{
  "specialDrops": {
    "egyptian_swift": {
      "item": "minecraft:cooked_beef",
      "count": 5
    },
    "antwerp_smerle_gray": {
      "item": "minecraft:raw_copper",
      "count": 7
    },
    "city": {
      "item": "minecraft:diamond",
      "count": 1
    },
    "antwerp_smerle_brown": {
      "item": "minecraft:raw_iron",
      "count": 3
    }
  },
  "dropChanceDay": 17000,
  "dropChanceNight": 5700,
  "specialDropChance": 100
}
```
