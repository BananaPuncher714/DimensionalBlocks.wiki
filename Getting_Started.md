## Adding DimensionalBlocks as a dependency
Using DimensionalBlocks in your plugin is fairly straightforward. Like all other libraries, you'll need to include it as a dependency. In addition, you'll need to make your plugin load at startup, so that you can register your blocks before the worlds get loaded. A sample plugin.yml might look something like this:
```yaml
name: CustomBlockExample
main: com.aaaaahhhhhhh.bananapuncher714.custom.blocks.CustomBlocks
version: 1.0.0
description: Yet Another Custom Block Plugin
author: BananaPuncher714
api-version: 1.13
load: STARTUP
depend:
- DimensionalBlocks
```

## Using the API
Get started with one of the topics below:
* [Creating a custom block](https://github.com/BananaPuncher714/DimensionalBlocks/wiki/Creating_a_custom_block)
* [DStates](https://github.com/BananaPuncher714/DimensionalBlocks/wiki/DStates)
* [DBlockData](https://github.com/BananaPuncher714/DimensionalBlocks/wiki/DBlockData)
* [DTileEntities](https://github.com/BananaPuncher714/DimensionalBlocks/wiki/DTileEntities)

## Tips and pointers
- Remember to register your blocks before you use them, and only once.
- It's best to keep a static instance of your blocks somewhere easily accessible, since only the block that you register gets used.
- Don't use states to store custom data that isn't relevant to the block itself. For example, don't use player names as a state.
- Always remember to update your block if you change the state somehow.
- If changing the redstone level or some other feature, remember to apply physics to save the changes.