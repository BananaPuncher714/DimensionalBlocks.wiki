## DBlock
To create a custom block, you need to make a class that extends [Dblock](https://bananapuncher714.github.io/DimensionalBlocks/com/aaaaahhhhhhh/bananapuncher714/dimensional/block/library/api/DBlock.html). This class serves as the base for your block and provides various useful methods to interact with the world.
```java
public class CustomBlock extends DBlock {
    public CustomBlock() {
        super( new DInfo( NamespacedKey.minecraft( "custom_block" ), Material.STONE.createBlockData() ) );
    }
  
    @Override
    public DState< ? >[] getStates() {
        return new DState< ? >[ 0 ];
    }
}
```
That's all you need to create a simple block. Now all you have to do is register it and you'll be good to go.

## DInfo
You can customize basic features of your block using a [DInfo](https://bananapuncher714.github.io/DimensionalBlocks/com/aaaaahhhhhhh/bananapuncher714/dimensional/block/library/api/DInfo.html) object. It allows you to specify various properties, such as blast resistance, map color, and what appearance your block takes on. Unfortunately, you *cannot* add new block models, so you'll have to stick to an already existing block.

## Registering our custom block
Now that you have your block class, the next step is to add it to the internal block registries. It's recommended that you keep you custom block object somewhere easily accessible because the instance that you register will be the only one that gets used. Do not register your block more than once, since that may break things.
```java
public class ExamplePlugin extends JavaPlugin {
    public static final CustomBlock CUSTOM_BLOCK = new CustomBlock();

    @Override
    public void onEnable() {
        DimensionalBlocks.register( CUSTOM_BLOCK );
    }
}
```

## Adding it to the world
Now that you've successfully registered your custom block, you need to find a way to place it in the world. You can set it either with the setblock command, or use the API to set it as well.

Setblock command:
`/setblock ~ ~ ~ custom_block`
Code:
```java
Location location;
DimensionalBlocks.setDBlockAt( CUSTOM_BLOCK, location );
```

## Next
- [Adding custom states](https://github.com/BananaPuncher714/DimensionalBlocks/wiki/DStates)