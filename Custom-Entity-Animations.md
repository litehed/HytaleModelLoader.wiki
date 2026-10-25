# Entity Animations

> For Minecraft 1.21.11. For 1.21.1, see [Entity Animations (1.21.1)](Custom-Entity-Animations-1.21.1).
 
This page covers animating entities drawn from a Hytale `.blockymodel` file. It assumes your entity is already set up as described in [Modded Entities(Modded-Entities).
 
Entity renderers pose the model every frame in `setupAnim`, which works like vanilla's. You can drive the pose from
`.blockyanim` files, from code, or both.
 
## Overview
 
- Override **`setupAnim`** in your renderer. It is called once per entity per frame.
- Add to the **`BlockyPose`** you are given. Everything you add is layered on top of the model's rest pose.
- All child bones follow their parent, so rotating a thigh also moves the calf and foot.
---
 
## Animation Files
 
Place animations in a folder named after the model. File names must be lowercase.
 
```
assets/<namespace>/animations/<model_name>/your_animation.blockyanim
```
 
Load one with `getAnimation` and play it with `pose.play`:
 
```java
@Override
protected void setupAnim(HytaleEntityRenderState state, BlockyPose pose) {
    pose.play(getAnimation(state, "your_animation"), state.ageInTicks * getAnimationUnitsPerTick());
}
```
 
The second argument is the time in animation units. `ageInTicks` counts game ticks, and `getAnimationUnitsPerTick()` converts them to animation units (`4` by default). Override it to speed up or slow down every animation on a renderer.
 
If a file is missing, `getAnimation` returns `null` and `pose.play` simply does nothing.
 
---
 
## Procedural Animations
 
Instead of (or alongside) a file, set bone rotations from code, the same way vanilla models do. The render state has the usual vanilla values, such as `ageInTicks`, `walkAnimationPos`, `walkAnimationSpeed`, `xRot` and `yRot`.
 
```java
@Override
protected void setupAnim(HytaleEntityRenderState state, BlockyPose pose) {
    float swing = state.walkAnimationPos * 0.6662f;
    float amount = Math.min(state.walkAnimationSpeed, 1.0f);
 
    pose.rotateX("R-Thigh", Mth.cos(swing) * 1.4f * amount);
    pose.rotateX("L-Thigh", Mth.cos(swing + Mth.PI) * 1.4f * amount);
    pose.rotateY("Head", state.yRot * Mth.DEG_TO_RAD);
}
```
 
The bone name must match the name in your `.blockymodel` exactly. Rotations are in radians, relative to the bone's rest orientation, and around the bone's own pivot.
 
---
 
## Combining Both
 
Every call adds to the pose, so you can play a file and put code on top of it:
 
```java
pose.play(getAnimation(state, "your_animation"), state.ageInTicks * getAnimationUnitsPerTick());
pose.rotateY("Head", state.yRot * Mth.DEG_TO_RAD);
```
 
Two other ways to play a file:
 
- `pose.play(animation, time, weight)` scales the animation from `0` to `1`, for blending two animations.
- `pose.playOverride(animation, time)` replaces the bones it animates instead of adding to them. Use it for one-shot actions that already include the whole pose, such as attacks, so they don't double up with a looping animation.
---
 
## Pose Methods
 
| Method | Effect |
|---|---|
| `rotate(node, x, y, z)`, `rotateX/Y/Z(node, angle)` | Rotation in radians |
| `translate(node, x, y, z)` | Offset in model units (32 per block) |
| `scale(node, x, y, z)` | Scales the bone's shape |
| `hide(node)` | Hides the bone's shape |
| `add(node, transform)` | Adds a `NodeTransform` directly |
| `play(animation, time)` | Adds a keyframe animation |
| `play(animation, time, weight)` | Adds a keyframe animation scaled by a weight |
| `playOverride(animation, time)` | Plays an animation that replaces the bones it animates |
 
`scale` and `hide` only affect that bone. They do not affect its children.
 
---
 
## Current Limitations
 
- There is no automatic crossfade between animations. A weight fades one animation in or out, but it adds to the other animation instead of blending with it.
- UV offset tracks (`shapeUvOffset`) are not supported.
- There are no animation events. Anything that needs to line up with the server, such as when an attack deals damage, is up to your entity.