To remove the spaghetti-like generation, the noise settings must be altered for every dimension that has that kind of generation. Thankfully, the Minecraft Overworld is usually the only one that does this. Take a look at how the noise settings look like here: [https://github.com/bisson2000/SparseOreClusters/tree/main/examples/example-datapack-spaghetti/data/minecraft/worldgen/noise_settings](https://github.com/bisson2000/SparseOreClusters/tree/main/examples/example-datapack-spaghetti/data/minecraft/worldgen/noise_settings)

## Steps to removing the spaghetti-like generation
1. in `data/minecraft/worldgen/noise_settings`, add the world you wish to remove the spaghetti-like generation. For example, you would add `overworld.json`
2. IMPORTANT: Make sure the contents of `overworld.json` is the same as your minecraft version. The example [here](https://github.com/bisson2000/SparseOreClusters/tree/main/examples/example-datapack-spaghetti/data/minecraft/worldgen/noise_settings) is for the 1.20.1 version.
3. Open that json. In it find the `ore_veins_enabled` line and set it to `false`. Here is the minecraft doc for it: [https://minecraft.fandom.com/wiki/Ore_vein](https://minecraft.fandom.com/wiki/Ore_vein)
4. Make sure this is loaded during world generation, not after.
5. You are done!