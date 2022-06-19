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

## Spawn Configuration
_Introduced in version 1.4.0_

The ability to configure spawning is still in development, but due to changes made in 1.19, some configuration was added. This configuration is done through adding biomes to tags. Assuming you have some knowledge of tags and datapacks, you can read below to see what these tags are.

### `pigeon_spawn_biomes_high`

**Tag Namespace:** `pigeons` <br />
**Tag Type:** Biome <br />
**File Name:** pigeon_spawn_biomes_high.json

Biomes in this tag will spawn pigeons in groups of 3-9 with a weight of 65.

**This tag does not contain any defaults**

### `pigeons_spawn_biomes_medium`

**Tag Namespace:** `pigeons` <br />
**Tag Type:** Biome <br />
**File Name:** pigeon_spawn_biomes_medium.json

Biomes in this tag will spawn pigeons in groups of 2-6 with a weight of 45.

<details>
<summary>Default Biomes/Values</summary>

- Forest/`minecraft:forest`
- Plains/`minecraft:plains`
</details>

### `pigeons_spawn_biomes_low`

**Tag Namespace:** `pigeons` <br />
**Tag Type::** Biome <br />
**File Name:** pigeon_spawn_biomes_low.json

Biomes in this tag will spawn pigeons in groups of 1-2 with a weight of 15.

<details>
<summary>Default Biomes/Values</summary>

- Jungle/`minecraft:jungle`
- Savanna/`minecraft:savanna`
</details>

_Note: In later versions, these tags will be replaced by a more "in-depth" spawn configuration system. They will still exist, so it won't completely break any configuration. However, you should upgrade to the new system when it releases._