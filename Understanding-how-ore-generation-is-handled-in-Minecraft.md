Before starting, here is a quick summary of how ore generation is handled in Minecraft. The following information focuses on what is important for this mod:

1. Ore generation relies on features. In other words, ore generation is a feature within Minecraft world generation.
2. In our case, we care about worldgen/configured_feature and worldgen/placed_feature.

- The folder worldgen/configured_feature controls how many ores appear within a cluster and which blocks it is allowed to replace.
- The folder worldgen/placed_feature controls at which level a cluster can generate, how many clusters can generate in a chunk, and other properties.
