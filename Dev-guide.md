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

TODO explanations

### Use on entity template:

```java
    public static final ItemUseOnEntityInstance MY_USE_ON_ENTITY_INSTANCE = new ItemUseOnEntityInstance(
            Item.class /* <-- targeted class */,
            true /* <-- allow subclasses */,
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

```java
    public static final ItemUseOnBlockInstance MY_USE_ON_BLOCK_INSTANCE = new ItemUseOnBlockInstance(
            Item.class /* <-- targeted class */,
            true /* <-- allow subclasses */,
            context -> {
                // Item#useOnBlock equivalent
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
            (player, blockHitResult, hand) -> {
                // this predicate is run on client side before launching the action
                // the action will be skipped if it returns false
                return true;
            }
    );
```

### Use template:

```java
    public static final ItemUseInstance MY_USE_INSTANCE = new ItemUseInstance(
            Item.class /* <-- targeted class */,
            true /* <-- allow subclasses */,
            (item, world, user, hand) -> {
                // Item#use equivalent
                return TypedActionResult.fail(user.getStackInHand(hand));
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
            (player, hand) -> {
                // this predicate is run on client side before launching the action
                // the action will be skipped if it returns false
                return true;
            }
    );
```

## Registering use actions

TODO explanations

### Use on entity:

```java
	@Override
	public void onInitialize() {
		UseActionRegistries.registerUseOnEntityAction(Identifier.of("namespace", "path"), MY_USE_ON_ENTITY_INSTANCE);
	}
```

### Use on block:

```java
	@Override
	public void onInitialize() {
		UseActionRegistries.registerUseOnBlockAction(Identifier.of("namespace", "path"), MY_USE_ON_BLOCK_INSTANCE);
	}
```

### Use:

```java
	@Override
	public void onInitialize() {
		UseActionRegistries.registerUseAction(Identifier.of("namespace", "path"), MY_USE_INSTANCE);
	}
```