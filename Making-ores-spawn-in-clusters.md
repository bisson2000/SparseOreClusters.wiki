Any ore from any mod can be spawned in clusters, as long as your Kubejs/datapack is configured properly **BEFORE WORLD GENERATION**. You may take a look at this example [https://github.com/bisson2000/SparseOreClusters/tree/main/examples/example-datapack-create/data](https://github.com/bisson2000/SparseOreClusters/tree/main/examples/example-datapack-create/data).

To achieve this, follow these steps:

## For Kubejs
1. In `kubejs/data`, create a directory with the modid of the ore you wish to make appear in a cluster. For example, if it is redstone from minecraft, you would create a directory named `minecraft`. If it were zinc from Create, then you would create a directory named `create`.
2. In `kubejs/data/yourmodid`, create a folder named `worldgen`
3. In `kubejs/data/yourmodid/worldgen`, create the folders named `configured_feature` and `placed_feature`
4. In `kubejs/data/yourmodid/worldgen/configured_feature`, add the json for the ore you wish to make appear as a cluster. For example, with minecraft redstone, you would add [ore_redstone.json](examples/example-datapack-create/data/minecraft/worldgen/configured_feature/ore_redstone.json)
5. In the json you added, change the size property to 64. 64 is the theoretical max. You can go higher at your own risk.
6. In `kubejs/data/yourmodid/worldgen/placed_feature`, add the json for the ore you wish to make appear as a cluster. For example, with minecraft redstone, you would add [ore_redstone.json](https://github.com/bisson2000/SparseOreClusters/blob/main/examples/example-datapack-create/data/minecraft/worldgen/placed_feature/ore_redstone.json) _and_ [ore_redstone_lower.json](https://github.com/bisson2000/SparseOreClusters/blob/main/examples/example-datapack-create/data/minecraft/worldgen/placed_feature/ore_redstone_lower.json)
7. In the subsection that states `"type": "minecraft:count"` in your jsons, change the count to represent how many clusters you want a single chunk to have. A value of 1 means that there will be a maximum of 1 cluster per chunk.
8. In each file, add the following inside (check [ore_redstone.json](https://github.com/bisson2000/SparseOreClusters/blob/main/examples/example-datapack-create/data/minecraft/worldgen/placed_feature/ore_redstone.json) as an example) :
```json
    {
      "type": "sparseoreclusters:center_chunk_placement"
    },
    {
      "type": "sparseoreclusters:spread_filter"
    },
```
9. In the config, you can change how often a chunk will have those features, and how much variety should be expected within a chunk.

## For a datapack:
1. In `yourDataPack/data`, create a directory with the modid of the ore you wish to make appear in a cluster. For example, if it is redstone from minecraft, you would create a directory named `minecraft`. If it were zinc from Create, then you would create a directory named `create`.
2. In `yourDataPack/data/yourmodid`, create a folder named `worldgen`
3. In `yourDataPack/data/yourmodid/worldgen`, create the folders named `configured_feature` and `placed_feature`
4. In `yourDataPack/data/yourmodid/worldgen/configured_feature`, add the json for the ore you wish to make appear as a cluster. For example, with minecraft redstone, you would add [ore_redstone.json](examples/example-datapack-create/data/minecraft/worldgen/configured_feature/ore_redstone.json)
5. In the json you added, change the size property to 64. 64 is the theoretical max. You can go higher at your own risk.
6. In `yourDataPack/data/yourmodid/worldgen/placed_feature`, add the json for the ore you wish to make appear as a cluster. For example, with minecraft redstone, you would add [ore_redstone.json](https://github.com/bisson2000/SparseOreClusters/blob/main/examples/example-datapack-create/data/minecraft/worldgen/placed_feature/ore_redstone.json) _and_ [ore_redstone_lower.json](https://github.com/bisson2000/SparseOreClusters/blob/main/examples/example-datapack-create/data/minecraft/worldgen/placed_feature/ore_redstone_lower.json)
7. In the subsection that states `"type": "minecraft:count"` in your jsons, change the count to represent how many clusters you want a single chunk to have. A value of 1 means that there will be a maximum of 1 cluster per chunk.
8. In each file, add the following inside (check [ore_redstone.json](https://github.com/bisson2000/SparseOreClusters/blob/main/examples/example-datapack-create/data/minecraft/worldgen/placed_feature/ore_redstone.json) as an example) :
```json
    {
      "type": "sparseoreclusters:center_chunk_placement"
    },
    {
      "type": "sparseoreclusters:spread_filter"
    },
```
9. In the config, you can change how often a chunk will have those features, and how much variety should be expected within a chunk.
10. Make sure that when your world loads, it loads with the datapack as well! I usually handle this by first creating a world, adding the datapack to it, then selecting `re-create world` in the option to make it load with the datapack. Remember, this mod will only work if the data is present during world generation!
