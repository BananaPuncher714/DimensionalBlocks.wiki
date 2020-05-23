## What are DTileEntities?
[DTileEntities](https://bananapuncher714.github.io/DimensionalBlocks/com/aaaaahhhhhhh/bananapuncher714/dimensional/block/library/api/DTileEntity.html) provide an easy way to save custom data over server restarts. The data is saved directly in the chunk files, so you don't need to worry about having desynced data or where to store it.

## Creating a custom DTileEntity
Creating a custom `DTileEntity` is very simple.
```java
public class TileEntityIntegerCounter extends DTileEntity {
    int counter = 0;

    public int increment() {
        return counter++;
    }
    
    public int get() {
      return counter;
    }

    @Override
    public void load( NBTCompound compound ) {
        counter = NBTEditor.getInt( compound, "current-count" );
    }

    @Override
    public void save( NBTCompound compound ) {
        compound.set( counter, "current-count" );
    }
}
```
The only methods that you'll need to implement are `save` and `load`. These are responsible for saving and loading your data when your block gets un/loaded. You can use `NBTEditor` to manipulate the compound. You can fetch the corresponding `DBlockData` and Location with provided methods.

## Registering your DTileEntity
Adding your tile entity is a bit different than adding a new `DState`. You will need to register it alongside with your custom block, along with a custom identifier.
```java
public class ExamplePlugin extends JavaPlugin {
    public static final CustomBlock CUSTOM_BLOCK = new CustomBlock();

    @Override
    public void onEnable() {
        DimensionalBlocks.register( CUSTOM_BLOCK, TileEntityIntegerCounter::new, "integer_counter" );
    }
}
```
You can register your tile entity with multiple blocks, under the same identifier if you wanted to make your tile entity associated with more than one block.

## Accessing your DTileEntity
Now that you've registered your tile entity with your block, you need some way to access it. You can use `DBlock.getTileEntity()` to fetch your tile entity, but you'll need to check what it is before you cast it.
```java
public class CustomBlock extends DBlock {
    private static final CustomStateBoolean ACTIVATED = new CustomStateBoolean( "activated" );

    public CustomBlock() { ... }
  
    @Override
    public BlockData getClientBlock( DBlockData data ) { ... }

    @Override
    public void onRegister() { ... }

    @Override
    public InteractionResult interact( DBlockData data, Location location, HumanEntity entity,
            boolean mainhand, CollisionResultBlock ray ) { ... }    

    @Override
    public void onProjectileHit( DBlockData data, Entity projectile, CollisionResultBlock ray ) {
        Location blockLocation = ray.getBlock().getLocation();
        DTileEntity tileEntity = getTileEntity( blockLocation );
        if ( tileEntity instanceof TileEntityIntegerCounter && projectile instanceof Arrow ) {
            TileEntityIntegerCounter counter = ( TileEntityIntegerCounter ) tileEntity;
            Bukkit.broadcastMessage( "Tile entity at " + blockLocation + " is " + counter.increment() );
        }
    }

    @Override
    public DState< ? >[] getStates() { ... }
}
```
 Now, when you restart your server and shoot the block again, you'll notice that the counter continues from where it left off when the server was stopped, rather than from the beginning

## Next
There's no more currently, but [DBlock](https://bananapuncher714.github.io/DimensionalBlocks/com/aaaaahhhhhhh/bananapuncher714/dimensional/block/library/api/DBlock.html) contains various methods for you to check out and play around with.