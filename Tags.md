## Pigeon Like Foods
File name: `pigeon_like_foods`

This tag chooses what items can be given to pigeons to tame or breed them. If the item is a food, the higher the hunger, the higher chance there will be to tame the pigeon. If the item is not a food, there is a 1 in 10 chance that the pigeon will be tamed.

### Predefined Items

* Wheat Seeds
* Pumpkin Seeds
* Melon Seeds
* Beetroot Seeds
* Bread

## Pigeon Love Foods
File name: `pigeon_love_foods`

This tag decides what items have a 50% chance of taming a pigeon. It is important to note that if an item has both tags, it will follow the logic of the `Pigeon Like Foods` tag.

_Note: On the 1.18.0-1 versions, pigeons will also follow these items. This feature doesn't exist on the 1.18.2 version because of code changes on Minecraft's side, and I haven't figured out the new method for doing this._

### Predefined Items

* Bread Crumbs

## Spawn Biome Tags

The tags below control what biomes pigeons spawn in, and in what amount they spawn. For more information about them, go [here](https://github.com/ThePoultryMan/Pigeons/wiki/Configuration#spawn-configuration)

- `pigeon_spawn_biomes_high`: High pigeon spawn rate.
- `pigeon_spawn_biomes_medium`: "Average" pigeon spawn rate.
- `pigeon_spawn_biomes_low`: Low pigeons spawn rate

_Note: In later versions, these tags will be replaced by a more "in-depth" spawn configuration system. They will still exist, so it won't completely break any configuration. However, you should upgrade to the new system when it releases._