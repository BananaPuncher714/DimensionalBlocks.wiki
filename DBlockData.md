## What is DBlockData?
Each block may contain multiple states, each with their own value. A [DBlockData](https://bananapuncher714.github.io/DimensionalBlocks/com/aaaaahhhhhhh/bananapuncher714/dimensional/block/library/api/DBlockData.html) is a configuration of all the possible states for that block. For every `DBlock` in the world, each one is represented by a `DBlockData`. This is what gets passed around, and is very similar to Bukkit's BlockState.

## How to use it
Your `DBlock` contains various methods that allow you to edit your `DBlockData`. Likewise, you can also set the default state, and edit what appearance the `DBlockData` should take on. Continuing on from the example before:
```java
public class CustomBlock extends DBlock {
    private static final CustomStateBoolean ACTIVATED = new CustomStateBoolean( "activated" );

    public CustomBlock() {
        super( new DInfo( NamespacedKey.minecraft( "custom_block" ), Material.STONE.createBlockData() ) );
    }
  
    @Override
    public BlockData getClientBlock( DBlockData data ) {
        BlockData craftData;
        if ( data.get( ACTIVATED ) ) {
            craftData = Material.POLISHED_ANDESITE.createBlockData();
        } else {
            craftData = Material.STONE.createBlockData();
        }
        
        return craftData;
    }

    @Override
    public void onRegister() {
        DBlockData defData = getDefaultBlockData();
        defData.set( ACTIVATED, false );
        defData.setAsDefault();
    }

    @Override
    public InteractionResult interact( DBlockData data, Location location, HumanEntity entity,
            boolean mainhand, CollisionResultBlock ray ) {
        if ( mainhand ) {
            // Get the current state and reverse it
            boolean isActivated = data.get( ACTIVATED );
            data.set( ACTIVATED, !isActivated );

            // Update our block at the location
            update( data, location );
            
            return InteractionResult.SUCCESS;
        }
        return InteractionResult.PASS;
    }    

    @Override
    public DState< ? >[] getStates() {
        return new DState< ? >[] { ACTIVATED };
    }
}
```
As you can see, inside our `onRegister` method, we set the default state to be non-activated. Next, inside our `getClientBlock` method, we determine which block data that the client sees our block as, for each state. Then, we override the `interact` method, which gets called whenever a player right clicks a block. Doing so will toggle the activated state, and after setting the new state, we update the `DBlockData` at the given location so that the changes are saved.

This example creates a block that switches between stone and polished andesite upon right click.

## Next
- [Adding custom data persistence](https://github.com/BananaPuncher714/DimensionalBlocks/wiki/DTileEntities)
