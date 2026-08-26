This page explains Gondwana's lightweight direct-drawing lighting helpers:

- `DirectRadialLight`
- `DirectLightLayer`
- `DirectDarknessOverlay`

These classes provide a modular way to add torch glows, player vision, and darkness/fog overlays without replacing Gondwana's renderer or introducing a full lighting engine.

---

## Table of contents

- [What this feature is](#what-this-feature-is)
- [What this feature is not](#what-this-feature-is-not)
- [Mental model](#mental-model)
- [When to use each class](#when-to-use-each-class)
- [Coordinate spaces](#coordinate-spaces)
- [Minimal setup checklist](#minimal-setup-checklist)
- [Recipe 1: draw one standalone torch glow](#recipe-1-draw-one-standalone-torch-glow)
- [Recipe 2: manage several torch lights](#recipe-2-manage-several-torch-lights)
- [Recipe 3: darken the view with player vision](#recipe-3-darken-the-view-with-player-vision)
- [Recipe 4: torch glow plus matching darkness reveal](#recipe-4-torch-glow-plus-matching-darkness-reveal)
- [Recipe 5: track an entire light layer](#recipe-5-track-an-entire-light-layer)
- [Recipe 6: player-held torch](#recipe-6-player-held-torch)
- [Recipe 7: manual reveal with no visible glow](#recipe-7-manual-reveal-with-no-visible-glow)
- [Recipe 8: temporary spell or pickup glow](#recipe-8-temporary-spell-or-pickup-glow)
- [Tuning guide](#tuning-guide)
- [Dirty rectangles and performance](#dirty-rectangles-and-performance)
- [Layering and Z-order](#layering-and-z-order)
- [Cleanup and scene changes](#cleanup-and-scene-changes)
- [Troubleshooting](#troubleshooting)
- [API quick reference](#api-quick-reference)
- [Summary](#summary)

---

## What this feature is

Direct lighting and darkness are **DirectDrawing-based visual effects**.

They are designed for common 2D/2.5D game visuals such as:

- torch glows
- lamp glows
- player vision circles
- dungeon darkness
- fog-of-war style darkness overlays
- magic sight
- temporary spell auras
- small localized visual lighting effects

The system is intentionally small. It is meant to be something a game can opt into when needed.

The helpers are useful when you want visuals like:

```text
The player is carrying a torch.
The dungeon is dark.
The torch creates a soft visible circle.
The torch glow flickers gently.
```

They are also useful for less literal effects:

```text
A magic item glows.
A stealth enemy has a vision radius.
A cutscene spotlights one part of the map.
A hazard gives off a pulsing aura.
```

---

## What this feature is not

This is not a full lighting engine.

It does not provide:

- shadows
- wall occlusion
- ray casting
- normal maps
- physically based lighting
- light bouncing
- tile-aware visibility blocking
- automatic line-of-sight logic

The helpers draw visual effects. Game logic still decides where lights are, which objects emit light, and whether a reveal source should exist.

For example, this system can draw a torch glow around a player. It does not automatically know that a stone wall should block the torch.

If your game needs wall-aware visibility, you can build that separately and use the result to decide which reveal sources should exist, where they should be, or how large they should be.

---

## Mental model

Think of the system as two independent halves:

```text
DirectRadialLight
  draws a warm glow over the scene

DirectDarknessOverlay
  draws darkness over the view
  then cuts soft reveal holes through it
```

Used together, they create the classic torch-in-a-dark-room effect:

```text
scene tiles and sprites
+ darkness overlay
- reveal hole around torch/player
+ warm radial torch glow
```

The darkness reveal and the visible light glow are separate on purpose.

That gives you four useful combinations:

| Combination | Result |
|---|---|
| Light only | Warm glow over normal scene |
| Darkness only | Whole view darkened |
| Darkness + manual reveal | Player vision / stealth vision / fog reveal |
| Darkness + tracked light | Torch glow and reveal hole move together |

---

## When to use each class

### Use `DirectRadialLight` when you want a visible glow

Use this when the effect itself should be visible:

- torch glow
- lantern glow
- spell aura
- explosion flash
- glowing crystal
- engine exhaust glow
- warm window light

You can use `DirectRadialLight` directly. You do **not** need `DirectLightLayer`.

### Use `DirectLightLayer` when you want to manage multiple lights

`DirectLightLayer` is a convenience owner/factory.

It is **not** a `SceneLayer`.

Use it when you want:

- a list of lights
- quick torch defaults
- easier cleanup
- `TrackLightLayer(...)` support from the darkness overlay

For one or two lights, direct `DirectRadialLight` construction is fine.

For many lights, `DirectLightLayer` keeps code cleaner.

### Use `DirectDarknessOverlay` when you want the view darkened

Use this when you want:

- a dark dungeon
- fog-like screen darkening
- player vision circles
- visibility holes around torches
- stealth / sight radius effects

`DirectDarknessOverlay` is view-space. It covers the target `View`.

Reveal sources are defined in world-space and projected through a scene layer.

---

## Coordinate spaces

The lighting helpers intentionally use Gondwana's existing coordinate model.

### `DirectRadialLight` uses world pixels

A light created at:

```csharp
new PointF(520, 320)
```

is centered at world pixel `(520, 320)` on its `SceneLayer`.

If the camera moves, the light remains attached to that world location.

If the view zooms, the light scales with the world.

### `DirectDarknessOverlay` covers a view

The darkness overlay is attached to a `View`, so it covers the view's viewport.

```csharp
var darkness = new DirectDarknessOverlay(
    renderSurfaceHost,
    mainView,
    dungeonLayer,
    "dungeon-darkness");
```

The `mainView` argument says:

```text
Cover this view with darkness.
```

The `dungeonLayer` argument says:

```text
Use this scene layer when converting reveal source world positions into screen positions.
```

For most games, use your main gameplay layer as the projection layer.

---

## Minimal setup checklist

To add a basic torch-in-darkness effect, you need these existing game objects:

```text
renderSurfaceHost
mainView
main gameplay SceneLayer, e.g. dungeonLayer
```

Then add:

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;
```

Then create:

1. a light
2. a darkness overlay
3. a tracking link between them

```csharp
var torch = new DirectRadialLight(
    Color.FromArgb(180, 255, 190, 80),
    renderSurfaceHost,
    dungeonLayer,
    new PointF(520, 320),
    120f,
    "torch-01");

var darkness = new DirectDarknessOverlay(
    renderSurfaceHost,
    mainView,
    dungeonLayer,
    "dungeon-darkness")
    .SetDarknessOpacity(190);

darkness.TrackLight(torch);
```

That is the smallest complete version of the paired effect.

---

## Recipe 1: draw one standalone torch glow

Use this when you only want a visible glow and do not want to darken the screen.

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;

var torch = new DirectRadialLight(
    lightColor: Color.FromArgb(180, 255, 190, 80),
    renderSurfaceHost: renderSurfaceHost,
    sceneLayer: dungeonLayer,
    centerWorldPx: new PointF(520, 320),
    radiusWorldPx: 120f,
    nickname: "torch-01");

torch.Intensity = 0.85f;
torch.FlickerEnabled = true;
torch.FlickerAmount = 0.08f;
torch.FlickerRefreshHz = 12;
torch.ZOrder = 10_000;
```

What you should see:

- a warm amber glow centered at world pixel `(520, 320)`
- a bright center
- a soft fade toward the edge
- subtle flicker if `FlickerEnabled` is true

This does not darken the rest of the scene. It only draws the glow.

On a bright scene, this may look subtle. On a dark scene, it should be obvious.

---

## Recipe 2: manage several torch lights

Use `DirectLightLayer` when you want a simple owner for multiple lights.

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;

var lights = new DirectLightLayer(renderSurfaceHost, dungeonLayer);

var torchA = lights.AddTorchLight(
    centerWorldPx: new PointF(256, 256),
    radiusWorldPx: 120f,
    nickname: "torch-a");

var torchB = lights.AddTorchLight(
    centerWorldPx: new PointF(768, 256),
    radiusWorldPx: 120f,
    nickname: "torch-b");

var torchC = lights.AddTorchLight(
    centerWorldPx: new PointF(512, 640),
    radiusWorldPx: 160f,
    nickname: "torch-c");
```

Then configure the lights:

```csharp
torchA.FlickerEnabled = true;
torchB.FlickerEnabled = true;
torchC.FlickerEnabled = true;

torchA.FlickerRefreshHz = 10;
torchB.FlickerRefreshHz = 12;
torchC.FlickerRefreshHz = 9;
```

What you should see:

- three separate torch glows
- each has its own radius
- each can flicker independently

`DirectLightLayer` does not draw anything by itself. It owns the `DirectRadialLight` instances.

---

## Recipe 3: darken the view with player vision

Use this when you want darkness and a player-visible area, but no warm torch glow.

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;

var darkness = new DirectDarknessOverlay(
    renderSurfaceHost,
    mainView,
    dungeonLayer,
    "dungeon-darkness")
    .SetDarknessColor(Color.Black)
    .SetDarknessOpacity(190)
    .SetInnerClearRadiusRatio(0.25f)
    .SetMidpointRadiusRatio(0.65f)
    .SetMidpointStrength(0.45f);

var playerVision = darkness.AddRevealSource(
    centerWorldPx: playerWorldCenterPx,
    radiusWorldPx: 180f,
    nickname: "player-vision");
```

During gameplay, move the reveal source as the player moves:

```csharp
playerVision.MoveTo(playerWorldCenterPx);
```

What you should see:

- the whole view is darkened
- the player has a soft circular visible area
- the visible area follows the player
- there is no warm glow, only a visibility hole

This is useful for player vision, stealth vision, fog reveal, or line-of-sight prototypes.

---

## Recipe 4: torch glow plus matching darkness reveal

This is the common dungeon torch setup.

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;

var torch = new DirectRadialLight(
    Color.FromArgb(180, 255, 190, 80),
    renderSurfaceHost,
    dungeonLayer,
    new PointF(520, 320),
    120f,
    "torch-01");

torch.FlickerEnabled = true;
torch.FlickerAmount = 0.08f;
torch.FlickerRefreshHz = 12;
torch.Intensity = 0.85f;
torch.ZOrder = 10_000;

var darkness = new DirectDarknessOverlay(
    renderSurfaceHost,
    mainView,
    dungeonLayer,
    "dungeon-darkness")
    .SetDarknessColor(Color.Black)
    .SetDarknessOpacity(190)
    .SetInnerClearRadiusRatio(0.20f)
    .SetMidpointRadiusRatio(0.62f)
    .SetMidpointStrength(0.45f);

darkness.TrackLight(torch);
```

`TrackLight(torch)` creates a reveal source that follows the light's:

- center
- radius
- intensity, unless intensity tracking is disabled

Now this:

```csharp
torch.MoveTo(new PointF(600, 360));
```

moves both:

```text
the visible torch glow
the darkness reveal hole
```

What you should see:

- the whole viewport becomes dark
- the area around the torch is visible
- the reveal has a soft falloff
- the torch glow appears inside/around the revealed area
- moving the torch moves both the glow and the visibility hole

---

## Recipe 5: track an entire light layer

Use `TrackLightLayer(...)` when you want the darkness overlay to automatically reveal around every light in a `DirectLightLayer`.

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;

var lights = new DirectLightLayer(renderSurfaceHost, dungeonLayer);

var darkness = new DirectDarknessOverlay(
    renderSurfaceHost,
    mainView,
    dungeonLayer,
    "dungeon-darkness")
    .SetDarknessOpacity(200);

darkness.TrackLightLayer(lights);

var torchA = lights.AddTorchLight(new PointF(300, 240), 100f, nickname: "torch-a");
var torchB = lights.AddTorchLight(new PointF(700, 420), 140f, nickname: "torch-b");
```

Because `TrackLightLayer` is active, both torches automatically get reveal sources.

Lights added later are also tracked:

```csharp
var torchC = lights.AddTorchLight(new PointF(900, 500), 120f, nickname: "torch-c");
```

Removing a light removes its tracked reveal source:

```csharp
lights.Remove(torchB);
```

What you should see:

- the view is darkened
- each torch creates a soft reveal hole
- each torch also draws its warm glow
- adding/removing lights updates the darkness overlay tracking

This is the cleanest setup for rooms with multiple torches or lamps.

---

## Recipe 6: player-held torch

A player-held torch is usually just a light that moves to the player's world center each update.

Setup:

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;

var playerTorch = new DirectRadialLight(
    Color.FromArgb(190, 255, 190, 80),
    renderSurfaceHost,
    dungeonLayer,
    playerWorldCenterPx,
    150f,
    "player-torch");

playerTorch.FlickerEnabled = true;
playerTorch.FlickerAmount = 0.08f;
playerTorch.FlickerRefreshHz = 12;
playerTorch.Intensity = 0.90f;
playerTorch.ZOrder = 10_000;

var darkness = new DirectDarknessOverlay(renderSurfaceHost, mainView, dungeonLayer)
    .SetDarknessOpacity(200);

darkness.TrackLight(
    playerTorch,
    radiusScale: 1.15f,
    intensityScale: 1.0f);
```

During gameplay:

```csharp
playerTorch.MoveTo(playerWorldCenterPx);
```

What you should see:

- the player carries a warm flickering light
- the visible area follows the player
- the reveal is slightly larger than the glow because `radiusScale` is `1.15f`

This pattern is useful for top-down dungeon games, cave scenes, night levels, and stealth prototypes.

---

## Recipe 7: manual reveal with no visible glow

Manual reveal sources are useful when visibility should exist without a visible light effect.

Examples:

- player vision
- enemy vision
- stealth detection radius
- magic detection
- scripted cutscene spotlight
- minimap reveal logic

```csharp
var darkness = new DirectDarknessOverlay(renderSurfaceHost, mainView, dungeonLayer)
    .SetDarknessOpacity(185);

var vision = darkness.AddRevealSource(
    centerWorldPx: playerWorldCenterPx,
    radiusWorldPx: 180f,
    nickname: "player-vision");
```

During gameplay:

```csharp
vision.MoveTo(playerWorldCenterPx);
```

Change the radius when a power-up is active:

```csharp
vision.SetRadius(260f);
```

Make the reveal weaker:

```csharp
vision.Intensity = 0.50f;
```

What you should see:

- the scene is dark
- the player has a visibility circle
- no warm glow is drawn
- lower intensity leaves some darkness inside the reveal

---

## Recipe 8: temporary spell or pickup glow

A temporary glow does not need a darkness overlay.

```csharp
var pickupGlow = new DirectRadialLight(
    Color.FromArgb(150, 120, 180, 255),
    renderSurfaceHost,
    dungeonLayer,
    pickupWorldCenterPx,
    80f,
    "mana-pickup-glow");

pickupGlow.Intensity = 0.70f;
pickupGlow.FlickerEnabled = true;
pickupGlow.FlickerAmount = 0.05f;
pickupGlow.FlickerRefreshHz = 8;
pickupGlow.ZOrder = 9_000;
```

When the pickup is collected:

```csharp
pickupGlow.Dispose();
```

What you should see:

- a small colored aura around the pickup
- optional subtle shimmer/flicker
- no darkness behavior unless you also use `DirectDarknessOverlay`

---

## Tuning guide

### Darkness opacity

Controls how dark the overlay is.

```csharp
darkness.SetDarknessOpacity(190);
```

Suggested values:

| Value | Result |
|---:|---|
| `60` | very light haze |
| `80` | light haze |
| `120` | dim scene |
| `160` | moody darkness |
| `190` | dungeon darkness |
| `220` | very dark |
| `240` | nearly black |

Start around `180` to `200` for a dungeon.

### Reveal radius

Controls how far the player or light can see.

```csharp
playerVision.SetRadius(180f);
torch.SetRadius(120f);
```

Suggested values:

| Radius | Result |
|---:|---|
| `60f` | small candle / item glow |
| `100f` | small torch |
| `150f` | player-held torch |
| `220f` | strong lantern / magic sight |
| `300f+` | large beacon / scripted reveal |

### Inner clear radius

Controls how much of the reveal circle is fully clear before falloff begins.

```csharp
darkness.SetInnerClearRadiusRatio(0.20f);
```

Suggested values:

| Value | Result |
|---:|---|
| `0.00f` | fade starts immediately |
| `0.15f` | small clear center |
| `0.25f` | comfortable player vision |
| `0.40f` | large clear center |
| `0.65f` | mostly clear with soft edge |

### Midpoint radius

Controls where the middle falloff stop occurs.

```csharp
darkness.SetMidpointRadiusRatio(0.62f);
```

Higher values make the reveal stay stronger farther from the center.

Suggested values:

| Value | Result |
|---:|---|
| `0.40f` | aggressive falloff |
| `0.60f` | balanced falloff |
| `0.75f` | wide, soft falloff |
| `0.90f` | reveal stays strong almost to edge |

### Midpoint strength

Controls how strong the reveal is at the midpoint.

```csharp
darkness.SetMidpointStrength(0.45f);
```

Higher values create a softer, wider reveal. Lower values make the edge fade more aggressively.

Suggested values:

| Value | Result |
|---:|---|
| `0.20f` | sharp/dim falloff |
| `0.45f` | balanced torch falloff |
| `0.70f` | soft broad reveal |
| `1.00f` | very strong until edge |

### Light intensity

Controls how strong the visible glow is.

```csharp
torch.Intensity = 0.85f;
```

Suggested values:

| Value | Result |
|---:|---|
| `0.25f` | faint glow |
| `0.50f` | mild glow |
| `0.85f` | strong torch |
| `1.00f` | maximum glow |

### Flicker

Flicker should usually be subtle.

```csharp
torch.FlickerEnabled = true;
torch.FlickerAmount = 0.08f;
torch.FlickerRefreshHz = 12;
```

Suggested values:

| Property | Suggested range |
|---|---:|
| `FlickerAmount` | `0.04f` to `0.12f` |
| `FlickerRefreshHz` | `8` to `15` |

Avoid very high flicker values unless the effect is intentionally unstable, magical, or hazardous.

### Light radius versus reveal radius

When tracking a light, you can scale the reveal independently:

```csharp
darkness.TrackLight(
    torch,
    radiusScale: 1.25f,
    intensityScale: 1.0f);
```

This is useful because visible glow radius and gameplay visibility radius are not always the same thing.

Common choices:

| Setup | Meaning |
|---|---|
| `radiusScale: 1.0f` | reveal matches glow radius |
| `radiusScale: 1.15f` | reveal slightly larger than glow |
| `radiusScale: 0.80f` | glow spills beyond clear vision |
| `intensityScale: 0.75f` | reveal remains partially dark |

### Disable intensity tracking

If a flickering light makes the darkness reveal pulse too much, disable intensity tracking:

```csharp
darkness.TrackLight(
    torch,
    radiusScale: 1.0f,
    intensityScale: 1.0f,
    trackIntensity: false);
```

The reveal will still follow position and radius, but it will not pulse with the torch's flicker.

---

## Dirty rectangles and performance

`DirectRadialLight` is bounded in world space.

That means its dirty area is the light's world bounds:

```text
center +/- radius
```

This works well with Gondwana's dirty-rectangle renderer because the light only affects a finite region.

When a light moves, the old and new bounds need to be redrawn. The helper handles that through its direct-drawing bounds.

`DirectDarknessOverlay` is different. It is view-sized.

When the darkness overlay or one of its reveal sources changes, it generally refreshes the full target viewport. This is intentional. The overlay covers the whole view, so the simplest correct behavior is to redraw the whole view overlay.

Performance guidance:

- A few torch lights are fine.
- Flicker at `8` to `15` Hz usually looks good.
- Avoid making every light flicker at full frame rate.
- A full-view darkness overlay is more expensive than a small bounded light.
- Use one darkness overlay per view unless you have a specific reason to do otherwise.
- GPU-backed rendering is the natural long-term home for large animated overlays.
- Bitmap rendering can still handle this, but full-view effects should be used thoughtfully.

Practical starting point:

```text
1 darkness overlay
1 player-held torch
0 to 10 static torches
flicker at 8-12 Hz
moderate radii
```

That is a reasonable first target for a dungeon scene.

---

## Layering and Z-order

These helpers are drawn through the DirectDrawing system, so `ZOrder` matters.

Suggested ordering:

```text
tiles and sprites
lower-Z direct drawings
DirectRadialLight glow
DirectDarknessOverlay
HUD/widgets/debug overlays
```

Typical values:

```csharp
torch.ZOrder = 10_000;
darkness.ZOrder = 20_000;
```

If the darkness appears above everything and hides the glow, either:

- the glow needs to be drawn after the darkness, or
- the reveal hole needs to expose the glow beneath, depending on the look you want.

For the common torch-in-darkness look, the practical intent is:

```text
darkness overlay creates visibility
light glow provides warm color inside/around that visibility
```

If the result looks wrong, first check `ZOrder`.

---

## Cleanup and scene changes

Direct drawings should be disposed when they are no longer needed.

For a standalone light:

```csharp
torch.Dispose();
```

For a temporary pickup glow:

```csharp
pickupGlow.Dispose();
```

For a darkness overlay:

```csharp
darkness.Dispose();
```

For a light owner, use whatever cleanup helper is provided by `DirectLightLayer`, or dispose/remove the lights it owns.

Good times to clean up:

- leaving a level
- changing scenes
- removing a torch object
- collecting a glowing pickup
- ending a spell effect
- closing a cutscene overlay

If a light remains visible after it should be gone, make sure the corresponding `DirectRadialLight` was disposed or removed from its owner.

If a reveal hole remains visible after a light is gone, make sure the darkness overlay is no longer tracking that light, or remove the manual reveal source.

---

## Troubleshooting

### I added a torch but the scene is not dark

`DirectRadialLight` only draws the glow.

Add `DirectDarknessOverlay` if you want the rest of the scene darkened.

```csharp
var darkness = new DirectDarknessOverlay(renderSurfaceHost, mainView, dungeonLayer)
    .SetDarknessOpacity(190);

darkness.TrackLight(torch);
```

### I added darkness but cannot see anything

Add at least one reveal source:

```csharp
darkness.AddRevealSource(playerWorldCenterPx, 180f);
```

or track a light:

```csharp
darkness.TrackLight(torch);
```

Also check that the reveal source is using the correct world position and that the overlay's projection layer is the layer where that world position makes sense.

### The torch glow is visible but the reveal does not move

Make sure you are moving the tracked `DirectRadialLight`, not just a separate game object.

```csharp
torch.MoveTo(playerWorldCenterPx);
```

If you are using manual reveal sources, move the reveal source directly.

```csharp
playerVision.MoveTo(playerWorldCenterPx);
```

### The reveal is offset from the torch

Check the `projectionLayer` used by `DirectDarknessOverlay`.

```csharp
var darkness = new DirectDarknessOverlay(
    renderSurfaceHost,
    mainView,
    dungeonLayer,
    "dungeon-darkness");
```

The `dungeonLayer` should usually be the same layer that the light's world coordinates are based on.

### The effect is too subtle

Try increasing the light intensity:

```csharp
torch.Intensity = 1.0f;
```

Try increasing darkness opacity:

```csharp
darkness.SetDarknessOpacity(210);
```

Try increasing the reveal radius:

```csharp
torch.SetRadius(160f);
```

### The effect is too harsh

Try lowering darkness opacity:

```csharp
darkness.SetDarknessOpacity(150);
```

Try increasing midpoint strength:

```csharp
darkness.SetMidpointStrength(0.70f);
```

Try increasing midpoint radius:

```csharp
darkness.SetMidpointRadiusRatio(0.75f);
```

### Flicker looks annoying

Reduce the amount:

```csharp
torch.FlickerAmount = 0.04f;
```

Lower the refresh rate:

```csharp
torch.FlickerRefreshHz = 8;
```

Or disable reveal intensity tracking:

```csharp
darkness.TrackLight(
    torch,
    radiusScale: 1.0f,
    intensityScale: 1.0f,
    trackIntensity: false);
```

### The effect is too expensive

Try:

- reducing darkness usage to one overlay per view
- lowering `FlickerRefreshHz`
- disabling reveal intensity tracking for flickering lights
- reducing the number of animated lights
- using smaller radii
- using fewer full-view overlays
- testing with GPU-backed rendering

---

## API quick reference

### `DirectRadialLight`

Create directly:

```csharp
var light = new DirectRadialLight(
    Color.FromArgb(180, 255, 190, 80),
    renderSurfaceHost,
    dungeonLayer,
    new PointF(520, 320),
    120f,
    "torch-01");
```

Common members:

```csharp
light.CenterWorldPx
light.RadiusWorldPx
light.LightColor
light.Intensity
light.EffectiveIntensity
light.BlendMode
light.FlickerEnabled
light.FlickerAmount
light.FlickerRefreshHz
light.MoveTo(new PointF(600, 360));
light.SetRadius(160f);
light.Dispose();
```

### `DirectLightLayer`

Create an owner:

```csharp
var lights = new DirectLightLayer(renderSurfaceHost, dungeonLayer);
```

Add torch-style lights:

```csharp
var torch = lights.AddTorchLight(
    new PointF(520, 320),
    120f,
    nickname: "torch-01");
```

Remove a light:

```csharp
lights.Remove(torch);
```

### `DirectDarknessOverlay`

Create an overlay:

```csharp
var darkness = new DirectDarknessOverlay(
    renderSurfaceHost,
    mainView,
    dungeonLayer,
    "dungeon-darkness");
```

Tune it:

```csharp
darkness
    .SetDarknessColor(Color.Black)
    .SetDarknessOpacity(190)
    .SetInnerClearRadiusRatio(0.20f)
    .SetMidpointRadiusRatio(0.62f)
    .SetMidpointStrength(0.45f);
```

Add manual reveal:

```csharp
var vision = darkness.AddRevealSource(playerWorldCenterPx, 180f, "player-vision");
vision.MoveTo(playerWorldCenterPx);
vision.SetRadius(220f);
vision.Intensity = 0.75f;
```

Track one light:

```csharp
darkness.TrackLight(torch);
```

Track one light with tuning:

```csharp
darkness.TrackLight(
    torch,
    radiusScale: 1.15f,
    intensityScale: 1.0f,
    trackIntensity: false);
```

Track a light owner:

```csharp
darkness.TrackLightLayer(lights);
```

---

## Summary

Use `DirectRadialLight` when you want a visible glow.

Use `DirectLightLayer` when you want to manage several glow lights conveniently.

Use `DirectDarknessOverlay` when you want the view darkened with soft visibility holes.

Use `TrackLight` or `TrackLightLayer` when you want the glow and reveal hole to stay synchronized automatically.

The system is deliberately DirectDrawing-based, modular, and renderer-friendly. It gives Gondwana a practical first lighting/darkness workflow without turning the engine into a full lighting engine before it needs to be one.
