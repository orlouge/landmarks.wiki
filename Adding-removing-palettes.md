## Datapack format
A datapack that adds or removes palettes should contain files in one or more of these folders:

    data/landmarks/landmarks_worldgen/generators/pond/type
    data/landmarks/landmarks_worldgen/generators/rocks/type
    data/landmarks/landmarks_worldgen/generators/fairy_ring/type
    data/landmarks/landmarks_worldgen/generators/clearing/type

For reference, the default palettes are in:
* [Ponds](https://github.com/orlouge/landmarks/tree/1.21/common/src/main/resources/data/landmarks/landmarks_worldgen/generators/pond/type)
* [Rocks](https://github.com/orlouge/landmarks/tree/1.21/common/src/main/resources/data/landmarks/landmarks_worldgen/generators/rocks/type)
* [Fairy Rings](https://github.com/orlouge/landmarks/tree/1.21/common/src/main/resources/data/landmarks/landmarks_worldgen/generators/fairy_ring/type)
* [Clearings](https://github.com/orlouge/landmarks/tree/1.21/common/src/main/resources/data/landmarks/landmarks_worldgen/generators/clearing/type)

## Disabling a palette
To disable a palette, find the relevant file from one of the links above and add a file to your datapack with the same name and location, containing this:

    {
      "weight": 0,
      "fallback": true
    }

## Adding/replacing a palette
The minimal structure of a JSON file adding a palette is this:

    {
      "palette": {
        "entries": {
          "name1": "value1",
          ...
        }
    }

The actual content in *entries* depends on the type of feature being edited. For instance, the entry with name "mushroom" in the fairy rings decides which blocks to use where the mushroom are placed. The value can be a block name (e.g. "red_mushroom") or a pattern from which a random block is chosen every time (e.g. "red_mushroom;brown_mushroom"). The special block "*" means "leave as it is, don't (re)place anything". Blocks beginning with "%" or "%?" are references to other entries in the same palette (which cannot be circular).
You can also specify multiple patterns as an entry values:

    "mushroom": [ "red_mushroom", "brown_mushroom", "red_mushroom;brown_mushroom" ]

This is equivalent to defining three palettes instead of one. One will always use red mushrooms, another one will always use brown mushroom, and the last one will mix red and brown mushroom in the same ring. 

### Optional fields
The "biome" field is a biome, a list of biome, or a biome tag that limits the biomes in which the palette is used:

    {
      "biome": "#minecraft:is_desert",
      "palette": {
        "entries": {...}
    }

The "fallback" field is false by default. If it's set to true, this palette is never chosen if at least one palette with fallback false is available under the current conditions. This is used to force certain biomes to always have some specific palettes. For instance, the non-biome-specific "mud" and "rocks" pond palettes have fallback set to true, while the "frozen" and "oasis" ones have fallback set to false, meaning that "mud" and "rocks" are never used in snowy and desert biomes.

The "weight" field (default is 1) causes a palette to be chosen more or less frequently than the others.

## Variants
The "rocks" feature has other files in which parts of the palette are defined:

    data/landmarks/landmarks_worldgen/generators/rocks/overgrown/yes Blocks for the overgrown variant of the rocks feature 
    data/landmarks/landmarks_worldgen/generators/rocks/flowers/... Flower palettes for the overgrown variant of the rocks feature 
    data/landmarks/landmarks_worldgen/generators/rocks/mossy/yes Blocks for the mossy variant of some palettes 

Note that the overgrown variant exist for every palette. You can add the mossy variant and the inverted noise variant (which inverts the top-bottom gradient) to your custom palette:

    "variants": {
      "mossy": ["no", {
        "variant_name": "yes",
        "has_variants": {"overgrown": "yes"}
      }],
      "layered_noise": ["normal", "inverted"]
    },