## Datapack format
A datapack that adds or removes palettes should contain files in one or more of these folders:

    data/landmarks/landmarks_worldgen/generators/pond/type
    data/landmarks/landmarks_worldgen/generators/rocks/type
    data/landmarks/landmarks_worldgen/generators/fairy_ring/type
    data/landmarks/landmarks_worldgen/generators/clearing/type

For reference, the default palettes are:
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

## Adding a palette
The minimal structure of a JSON file adding a palette is this:

    {
      "palette": {
        "entries": {
          "name1": "value1",
          ...
        }
    }

The actual content in *entries* depends on the type of feature being edited. For instance, the entry with name "mushroom" in the fairy rings decides which blocks to use where the mushroom are placed. The value can be a block name (e.g. "red_mushroom") or a pattern from which a random block is chosen every time (e.g. "red_mushroom;brown_mushroom"). The special block "*" means "leave as it is, don't (re)place anything". 