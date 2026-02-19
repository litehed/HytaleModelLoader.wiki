# Custom Blocks & Items

This page covers adding custom blocks and items to your mod using Hytale Model Loader.
There are three cases: simple blocks, directional blocks, and standalone items.

## Simple Block

A simple block requires no custom Java class. The pot is used as an example here.

**File structure:**
```
assets/<namespace>/
├── blockstates/
│   └── block_name.json
├── models/
│   ├── block/
│   │   └── block_name.json
│   ├── item/
│   │   └── block_name.json
│   └── block_name.blockymodel
├── items/
│   └── block_name.json
└── textures/
    └── block/
        └── block_name_texture.png
```

**1. Register the block and block item**
```java
public static final DeferredBlock<Block> BLOCK_NAME = BLOCKS.registerSimpleBlock("block_name", () -> BlockBehaviour.Properties.of().noOcclusion());

public static final DeferredItem BLOCK_NAME_ITEM = ITEMS.registerSimpleBlockItem("block_name", BlockInit.BLOCK_NAME);
```

**2. Blockstate** - `blockstates/block_name.json`
```json
{
  "variants": {
    "": {
      "model": "<namespace>:block/block_name"
    }
  }
}
```

**3. Block model** - `models/block/block_name.json`
```json
{
  "loader": "hytalemodelloader:blockymodel_loader",
  "model": "<namespace>:models/block_name.blockymodel",
  "render_type": "minecraft:cutout",
  "textures": {
    "texture": "<namespace>:block/block_name_texture",
    "particle": "<namespace>:block/block_name_texture"
  },
  "transform": {
    "scale": [0.6, 0.6, 0.6],
    "translation": [-0.4, -0.6, -0.4]
  }
}
```

> The `transform` field works for these custom models. In the example the block is scaled and then recentered on the block it was placed.

**4. Item model** - `models/item/block_name.json`
```json
{
  "parent": "<namespace>:block/block_name"
}
```

**5. Item definition** - `items/block_name.json`
```json
{
  "model": {
    "type": "minecraft:model",
    "model": "<namespace>:item/block_name"
  }
}
```

**6. Place your files**
- `.blockymodel` in `models/block_name.blockymodel`
- Texture in `textures/block/block_name_texture.png`

---

## Directional Block

Directional blocks face the player when placed. They extend `HytaleBlockBase`
instead of using `registerSimpleBlock`, which automatically adds the `FACING` block state property. I've noticed many models are better with rotation logic.

**Registration:**
```java
public static final DeferredBlock BLOCK_NAME = BLOCKS.registerBlock("block_name", HytaleBlockBase::new);
public static final DeferredItem BLOCK_NAME_ITEM = ITEMS.registerSimpleBlockItem("block_name", BlockInit.BLOCK_NAME);
```

**The only difference from a simple block is the blockstate JSON**, which needs a variant for each
direction. The `y` rotation values rotate the model to match:

`blockstates/block_name.json`
```json
{
  "variants": {
    "facing=north": { "model": "<namespace>:block/block_name", "y": 180 },
    "facing=east":  { "model": "<namespace>:block/block_name", "y": 270 },
    "facing=south": { "model": "<namespace>:block/block_name" },
    "facing=west":  { "model": "<namespace>:block/block_name", "y": 90 }
  }
}
```

The reason I added this is often block rotation won't work flawlessly. These models were made with strange offsets and rotations, so the block state y values may need to be switched around depending on the model.

All other files (block model, item model, item definition, texture, `.blockymodel`) are identical
to the simple block setup above.

---

## Standalone Item

A standalone item has no block. The only files required are the item definition, item model JSON,
and the `.blockymodel` file itself.

**Registration:**
```java
public static final DeferredItem ITEM_NAME = ITEMS.registerSimpleItem("item_name");
```

**Item definition** - `items/item_name.json`
```json
{
  "model": {
    "type": "minecraft:model",
    "model": "<namespace>:item/item_name"
  }
}
```

**Item model** - `models/item/item_name.json`
```json
{
  "loader": "hytalemodelloader:blockymodel_loader",
  "model": "<namespace>:models/item_name.blockymodel",
  "textures": {
    "texture": "<namespace>:item/item_name_texture"
  }
}
```

**Place your files:**
- `.blockymodel` in `models/item_name.blockymodel`
- Texture in `textures/item/item_name_texture.png`
