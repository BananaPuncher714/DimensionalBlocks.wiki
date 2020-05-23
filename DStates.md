## What is a DState?
A [DState](https://bananapuncher714.github.io/DimensionalBlocks/com/aaaaahhhhhhh/bananapuncher714/dimensional/block/library/api/DState.html) represents how your block appears in the world. A DBlock may have more than one `DState`, and each `DState` may have various configurations. A sample `DState` might determine which direction a block is facing, or whether it is activated or provides light. It is nothing more than a setting, but you can use that to determine your blocks' behavior.

## Creating your own state
To create a custom state, extend `DState< T >`.
```java
public class CustomStateBoolean extends DState< Boolean > {
    public CustomStateBoolean( String id ) {
        super( id, Boolean.class );
    }

    @Override
    public String convertToString( Boolean value ) {
        return Boolean.toString( value );
    }

    @Override
    public Optional< Boolean > getFrom( String value ) {
        if ( value.equalsIgnoreCase( "true" ) || value.equalsIgnoreCase( "false" ) ) {
            return Optional.of( Boolean.valueOf( value.toUpperCase() ) );
        }
        return Optional.empty();
    }

    @Override
    public Collection< Boolean > getValues() {
        return Arrays.asList( true, false );
    }
}
```

## Applying your own state
Now that you have a custom state, you'll want to apply it to a block. We'll use the example from the page before.
```java
public class CustomBlock extends DBlock {
    private static final CustomStateBoolean ACTIVATED = new CustomStateBoolean( "activated" );

    public CustomBlock() {
        super( new DInfo( NamespacedKey.minecraft( "custom_block" ), Material.STONE.createBlockData() ) );
    }
  
    @Override
    public DState< ? >[] getStates() {
        return new DState< ? >[] { ACTIVATED };
    }
}
```
It's a good idea to keep your states somewhere easily accessible.

## Default DStates
**DBL** provides some commonly used DStates so that you don't have to implement them yourself. They are:
- `DStateBoolean` - True or false
- `DStateInteger` - Provides a range of integers
- `DStateEnum` - Accepts any enum or specific enum values

## Next
- [Manipulating DBlockData](https://github.com/BananaPuncher714/DimensionalBlocks/wiki/DblockData)