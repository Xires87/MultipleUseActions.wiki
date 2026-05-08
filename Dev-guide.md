## Adding this mod as a dependency

```groovy
repositories {
	mavenCentral()
	maven { url 'https://jitpack.io' }
}

dependencies {
	modImplementation "com.github.Xires87:MultipleUseActions:0.1.0"
}
```

## Creating use actions

### Use on entity template:

```java
    public static final ItemUseOnEntityInstance MY_USE_ON_ENTITY_INSTANCE = new ItemUseOnEntityInstance(
            Item.class,
            true,
            (stack, user, entity, hand) -> {
                // Item#useOnEntity equivalent
                return ActionResult.FAIL;
            },
            (world, user, stack, remainingUseTicks) -> {
                // Item#tickUsage equivalent
            },
            (stack, world, user, remainingUseTicks) -> {
                // Item#onStoppedUsing equivalent
            },
            (stack, world, user) -> {
                // Item#finishUsing equivalent
                return stack;
            },
            (stack, user) -> {
                // Item#getMaxUseTime equivalent
                return 0;
            },
            stack -> {
                // Item#getUseAction equivalent
                return UseAction.NONE;
            },
            stack -> {
                // Item#isUsedOnRelease equivalent
                return false;
            },
            (player, entity, entityHitResult, hand) -> {
                // this predicate is run on client side before launching the action
                // the action will be skipped if it returns false
                return true;
            }
    );
```

### Use on block template:


## Registering use actions

TODO