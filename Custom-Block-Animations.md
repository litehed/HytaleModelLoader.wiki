# Block Animations

> For Minecraft 1.21.11. For 1.21.1, see [Block Animations (1.21.1)](Custom-Block-Animations-1.21.1).

This page covers how to implement animated blocks using Hytale Model Loader. The system has four
moving parts: the **block class**, the **block entity**, the **render state**, and the **renderer**.
The chest is used as the example throughout.

## Overview

- The **block class** handles player interaction and drives the ticker
- The **block entity** tracks animation state and syncs it to clients
- The **render state** holds what the renderer needs from the block entity
- The **renderer** poses the model every frame in `setupAnim`
---

## 1. The Block Class

Your block must implement `EntityBlock` and extend `HytaleBlockBase`. Two things are required
beyond a normal block: a ticker that drives the animation clock, and `RenderShape.INVISIBLE` so
Minecraft doesn't try to render a vanilla model on top.
```java
public class HytaleChest extends HytaleBlockBase implements EntityBlock {

    public HytaleChest(Properties properties) {
        super(properties);
    }

    @Override
    public @Nullable BlockEntity newBlockEntity(BlockPos pos, BlockState state) {
        return new AnimatedChestBlockEntity(pos, state);
    }

    // Drive the animation tick on the client
    @Override
    public @Nullable <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level level, BlockState state,
                                                                             BlockEntityType<T> type) {
        if (!level.isClientSide()) return null;
        return (lvl, pos, blockState, blockEntity) -> {
            if (blockEntity instanceof AnimatedChestBlockEntity chest) {
                AnimatedChestBlockEntity.clientTick(lvl, pos, blockState, chest);
            }
        };
    }

    // Prevents Minecraft rendering a vanilla model
    @Override
    protected RenderShape getRenderShape(BlockState state) {
        return RenderShape.INVISIBLE;
    }

    // Trigger state changes however your block needs to
    @Override
    protected InteractionResult useWithoutItem(BlockState state, Level level, BlockPos pos,
                                               Player player, BlockHitResult hitResult) {
        if (level.isClientSide()) {
            BlockEntity entity = level.getBlockEntity(pos);
            if (entity instanceof AnimatedChestBlockEntity chest) {
                if (chest.isOpen()) chest.closeChest();
                else chest.openChest();
            }
        }
        return InteractionResult.SUCCESS;
    }
}
```

---

## 2. The Block Entity

Your block entity extends `HytaleBlockEntity` and is responsible for three things: tracking the
animation tick, tracking your custom state (e.g. open/closed), and syncing that state to clients
when it changes.
```java
public class AnimatedChestBlockEntity extends HytaleBlockEntity {

    private static final String NBT_KEY = "ChestData";
    private static final String NBT_IS_OPEN = "IsOpen";

    private boolean isOpen = false;
    private int animationTick = 0;
    private boolean lastKnownOpen = false;

    public AnimatedChestBlockEntity(BlockPos pos, BlockState state) {
        // The last argument must match the model name used in your block model JSON
        super(BlockEntityInit.CHEST_TEST_ENT.get(), pos, state, "chest_small");
    }

    // Called by the ticker - increments the clock the renderer samples against
    public static void clientTick(Level level, BlockPos pos, BlockState state,
                                  AnimatedChestBlockEntity be) {
        be.animationTick++;
    }

    @Override
    public int getAnimationTick() {
        return animationTick;
    }

    // State change methods - reset the tick and sync to clients for swapping animations
    public void openChest() {
        if (!isOpen) {
            animationTick = 0;
            isOpen = true;
            setChanged();
            syncToClients();
        }
    }

    public void closeChest() {
        if (isOpen) {
            animationTick = 0;
            isOpen = false;
            setChanged();
            syncToClients();
        }
    }

    public boolean isOpen() { return isOpen; }

    // Save your custom state to NBT
    @Override
    protected void saveAnimationData(ValueOutput output) {
        CompoundTag tag = new CompoundTag();
        tag.putBoolean(NBT_IS_OPEN, isOpen);
        output.store(NBT_KEY, CompoundTag.CODEC, tag);
    }

    // Load it back - reset the tick if state changed since last sync
    @Override
    protected void loadAnimationData(ValueInput input) {
        input.read(NBT_KEY, CompoundTag.CODEC).ifPresent(tag -> {
            boolean newOpen = tag.getBoolean(NBT_IS_OPEN).orElse(false);
            if (newOpen != lastKnownOpen) {
                animationTick = 0;
                lastKnownOpen = newOpen;
            }
            isOpen = newOpen;
        });
    }

    private void syncToClients() {
        if (level != null && !level.isClientSide()) {
            level.blockEntityChanged(getBlockPos());
        }
    }
}
```

> **Note:** The animation tick is reset to `0` whenever state changes. This ensures the animation
> always plays from the beginning when transitioning between open and closed.

---

## 3. The Render State

The render state is a simple data class that carries everything the renderer needs from the block
entity. It extends `HytaleBlockEntityRenderState` and adds whatever custom fields your animation logic requires.
```java
public class AnimatedChestRenderState extends HytaleBlockEntityRenderState {
    public boolean isOpen;
}
```

---

## 4. The Renderer

Your renderer extends `HytaleBlockEntityRenderer` typed to your block entity and render state.
There are two methods to implement: `extractAdditionalRenderState` copies data from the block
entity into the render state, and `setupAnim` uses that state to pose the model.
```java
public class AnimatedChestRenderer extends HytaleBlockEntityRenderer<AnimatedChestBlockEntity, AnimatedChestRenderState> {

    private static final Identifier ANIM_OPEN =
            Identifier.fromNamespaceAndPath(YourMod.MODID,
                    "animations/chest_small/chest_open.blockyanim");

    private static final Identifier ANIM_CLOSE =
            Identifier.fromNamespaceAndPath(YourMod.MODID,
                    "animations/chest_small/chest_close.blockyanim");

    public AnimatedChestRenderer(BlockEntityRendererProvider.Context context) {
        super(context);
    }

    @Override
    public AnimatedChestRenderState createRenderState() {
        return new AnimatedChestRenderState();
    }

    // Copy what you need from the block entity into the render state
    @Override
    protected void extractAdditionalRenderState(AnimatedChestBlockEntity blockEntity,
                                                AnimatedChestRenderState renderState,
                                                float partialTick) {
        renderState.isOpen = blockEntity.isOpen();
    }

    // Pick the right animation and play it at the current time
    @Override
    protected void setupAnim(AnimatedChestRenderState renderState, BlockyPose pose) {
        BlockyAnimationPlayer player = getOrCreatePlayer(renderState.isOpen ? ANIM_OPEN : ANIM_CLOSE);
        if (player == null) return;

        float time = renderState.ageInTicks;
        float duration = player.getAnimationDuration();
        if (renderState.isOpen) {
            // Stay on the last frame, even if the file is set to loop
            pose.play(player, Math.min(time, Math.nextDown(duration)));
        } else if (time < duration) {
            // Once it has finished closing, the rest pose takes over
            pose.play(player, time);
        }
    }
}
```
In this example, we assumed the model's rest pose is the closed chest.

Animation files are loaded by identifier and sampled using `ageInTicks`, which comes from
`HytaleBlockEntityRenderState` and is automatically populated from your block entity's `getAnimationTick()`.

**Animation file location:**
```
assets/<modid>/animations/<model_name>/your_animation.blockyanim
```

**Model and texture:** The model name given to `HytaleBlockEntity` is resolved to
`models/<model_name>.blockymodel` and `textures/block/<model_name>_texture.png`.

---

## 5. Registration

Register your block entity in your `BlockEntityInit` and your renderer in your client setup. Don't forget to register your block and block item as well.
```java
// BlockEntityInit.java
public static final Supplier<BlockEntityType<AnimatedChestBlockEntity>> CHEST_TEST_ENT = BLOCK_ENTITIES.register(
            "hytale_chest", () -> new BlockEntityType<>(
                    AnimatedChestBlockEntity::new,
                    false,
                    BlockInit.SMALL_CHEST.get()
            )
    );
```
```java
public static final DeferredBlock<Block> SMALL_CHEST = BLOCKS.registerBlock("chest_small", HytaleChest::new);
```
```java
public static final DeferredItem<BlockItem> SMALL_CHEST = ITEMS.registerSimpleBlockItem("chest_small", BlockInit.SMALL_CHEST);
```
```java
// Client setup - wherever you register your other block entity renderers
@SubscribeEvent
public static void registerRenderers(EntityRenderersEvent.RegisterRenderers event) {
    event.registerBlockEntityRenderer(BlockEntityInit.CHEST_TEST_ENT.get(), AnimatedChestRenderer::new);
}
```

## Procedural Animations

Instead of (or alongside) a `.blockyanim` file, you can pose bones directly in `setupAnim` with
the `BlockyPose`. The node name must exactly match the bone name in your `.blockymodel` file.

```java
pose.rotateX("Lid", angle);                  // Rotate a bone in radians, also rotateY and rotateZ
pose.rotate("Lid", x, y, z);                 // Rotate around all three axes
pose.translate("Lid", x, y, z);              // Move a bone, in model units (32 per block)
pose.scale("Lid", x, y, z);                  // Scale the bone's shape
pose.hide("Lid");                            // Hide the bone's shape
pose.add("Lid", NodeTransform.rotation(q));  // Add a NodeTransform directly
```

Rotations are relative to the bone's rest orientation and pivot.

### Example - Sinusoidal Lid Rotation
```java
@Override
protected void setupAnim(AnimatedChestRenderState renderState, BlockyPose pose) {
    float angle = (float) Math.sin(renderState.ageInTicks * ANIMATION_SPEED) * MAX_LID_ANGLE;
    pose.rotateX("Lid", (float) Math.toRadians(-Math.abs(angle)));
}
```

`ageInTicks` increments every client tick, so passing it into a `Math.sin()` produces a smooth
repeating motion. Multiply by a small speed constant to control how fast it oscillates, and by a
max angle to control how far it rotates.

### Combining Procedural and File-Based Animations

Everything you add to the pose can stack. This means you can play a file and put the procedural code on top.
```java
@Override
protected void setupAnim(AnimatedChestRenderState renderState, BlockyPose pose) {
    // File-based animation drives most bones
    pose.play(getOrCreatePlayer(animId), renderState.ageInTicks);

    // Procedural transform is added on top
    float angle = (float) Math.sin(renderState.ageInTicks * 0.05f) * 15f;
    pose.rotateX("Lid", (float) Math.toRadians(-Math.abs(angle)));
}
```

If the file and your code both rotate the same bone, the rotations multiply, so the bone does both.
`pose.playOverride(player, time)` plays a file that replaces whatever is already in the pose for
the bones it animates.

`add` combines a transform with anything already set for that node. Positions add, rotations
multiply, scales multiply, and visibility is combined, so you don't need to merge by hand.

> **Note:** When making procedural animations, remember that all child nodes will be transformed as attached to their parent node. `scale` and `hide` are the only two that affect only the bone they are applied to.