# Custom Entities
 
This page covers adding mobs to your mod that are drawn from a Hytale `.blockymodel` file.
  
Unlike blocks and items, entities do **not** use a model JSON, blockstate, or item definition. The renderer loads the
`.blockymodel` file directly, so there are only two asset files to place and a few Java classes to write.

To make an entity move, see [Custom Entity Animations](Custom-Entity-Animations). Without an animation, an entity renders in the model's rest pose.

** Entity Asset Structure:**
```
assets/<namespace>/
├── models/
│   └── entity_name.blockymodel
├── textures/
│   └── entity/
│       └── entity_name.png
└── animations/               (optional)
    └── entity_name/
        └── idle.blockyanim
```

The name `entity_name` is what your renderer returns from `getModelName`. It picks both files, so the model and texture must share it.

Most of the entity creation should remain the same as creating one for any other mod.
  
---

## Renderer
 
Extend `HytaleEntityRenderer`; for the most part, it will work like the vanilla mob renderer.

```java
public class ExampleRenderer extends HytaleEntityRenderer<ExampleEntity, HytaleEntityRenderState> {
 
    public ExampleRenderer(EntityRendererProvider.Context context) {
        super(context, 0.4f); // shadow radius
    }
 
    @Override
    public HytaleEntityRenderState createRenderState() {
        return new HytaleEntityRenderState();
    }
 
    @Override
    protected String getModelName(ExampleEntity entity) {
        return "entity_name";
    }
 
    @Override
    protected float getModelScale() {
        return 0.6f;
    }
}
```

`getModelName` picks both files, so the model and texture must share that name, as stated earlier. `getModelScale` is optional and
defaults to `1.0`.

---
 
## Size and Orientation
 
- **Front:** the front of a model is +Z, the same as for blocks.
- **Origin:** the model's `Origin` node is the entity's feet.
- **Scale:** models are drawn at 32 model units per block, so many Hytale characters are bigger than Minecraft mobs. A
  goblin is about 2.6 blocks tall at full size, and a `getModelScale` of `0.6` brings it to about 1.6 blocks.
- **Hitbox:** the size in your `EntityType` is separate from `getModelScale`. Change both so they match.

If a single-sided plane (a tongue, a leaf) is missing from some angles, draw without back-face culling:
```java
@Override
protected RenderType createRenderType(Identifier texture) {
    return RenderTypes.entityCutoutNoCull(texture);
}
```
  
---
 
## Current Limitations
 
- Mobs only. Other living entities are not supported.
- No render layers. Armor, held items, and other vanilla layers don't render.
- No glow outline from the Glowing effect.
