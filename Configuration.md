_All the following information is only relevant to the TOML config system introduced in 1.5.0_

## Special Drops

The special drop for each pigeon type can be configured. The default values can be found [here](#default-config).

### Values

* **item** - The item that the pigeon type will drop.
* **count** - The amount of items that will be dropped.

<details>
<summary>Code Example</summary>

<br>

_count_ needs to be a number without decimals, and it shouldn't have quotes around it.

```toml
[special_drops.city]
    item = "minecraft:nether_star"
    count = 11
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

```toml
[drop_chances]
    special = 50
    night = 3500
    day = 14500
```

</details>

## Spawn Configuration
### Tags
_Introduced in version 1.4.0_

To configure what biomes Pigeons spawn in, you must use biome tags. The settings of these tags can [be configured](https://github.com/ThePoultryMan/Pigeons/wiki/Configuration#configuration-file) as well.

#### `pigeon_spawn_biomes_high`

**Tag Namespace:** `pigeons` <br />
**Tag Type:** Biome <br />
**File Name:** pigeon_spawn_biomes_high.json

(By default) Biomes in this tag will spawn pigeons in groups of 3-9 with a weight of 65.

**This tag does not contain any defaults**

#### `pigeons_spawn_biomes_medium`

**Tag Namespace:** `pigeons` <br />
**Tag Type:** Biome <br />
**File Name:** pigeon_spawn_biomes_medium.json

(By default) Biomes in this tag will spawn pigeons in groups of 2-6 with a weight of 45.

<details>
<summary>Default Biomes/Values</summary>

- Forest/`minecraft:forest`
- Plains/`minecraft:plains`
</details>

#### `pigeons_spawn_biomes_low`

**Tag Namespace:** `pigeons` <br />
**Tag Type::** Biome <br />
**File Name:** pigeon_spawn_biomes_low.json

(By default) Biomes in this tag will spawn pigeons in groups of 1-2 with a weight of 15.

<details>
<summary>Default Biomes/Values</summary>

- Jungle/`minecraft:jungle`
- Savanna/`minecraft:savanna`
</details>

### Configuration File

Each tag has a matching section in the config file that controls the values associated with the tag.

#### Values

- Weight: (Basically) How often the pigeons will spawn in biomes with that tag.
- The upper limit for how many pigeons will spawn in a group.
- Min Group: The lower limit for how many pigeons will spawn in a group.

<details>
<summary>Code Example</summary>

```toml
[spawning.medium]
    weight = 35
    max_group = 5
    min_group = 3
```

</details>

## Default Config

```toml
# A lower number will lead to a higher chance of dropping.
[drop_chances]
    # If set to 1 or below, the value will be overriden and set to 2.
    special = 100
    night = 5700
    day = 17000

# Weight: (Basically) How often the pigeons will spawn. Max Group: The upper limit for how many pigeons
# will spawn in a group. Min Group: The lower limit for how many pigeons will spawn in a group.
[spawning]
    # No biomes are in here, by default.
    [spawning.high]
        weight = 65
        max_group = 9
        min_group = 3
    # Jungle and Savanna are included, by default.
    [spawning.low]
        weight = 15
        max_group = 2
        min_group = 1
    # Plains and Forest (oak) are included, by default.
    [spawning.medium]
        weight = 45
        max_group = 6
        min_group = 2

[special_drops]

    [special_drops.city]
        item = "minecraft:diamond"
        count = 1

    [special_drops.egyptian]
        item = "minecraft:cooked_beef"
        count = 5

    [special_drops.antwerp_gray]
        item = "minecraft:raw_copper"
        count = 7

    [special_drops.antwerp_brown]
        item = "minecraft:raw_iron"
        count = 3

[common_drops]
    drops = [
        "minecraft:wheat_seeds",
        "minecraft:beetroot_seeds",
        "minecraaft:melon_seeds",
        "minecraft:pumpkin_seeds",
        "minecraft:raw_iron",
        "minecraft:dirt"
    ]
```