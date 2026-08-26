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
- [The main classes](#the-main-classes)
- [Basic torch light](#basic-torch-light)
- [Darkness with automatic torch reveal](#darkness-with-automatic-torch-reveal)
- [Tracking an entire light layer](#tracking-an-entire-light-layer)
- [Manual reveal sources](#manual-reveal-sources)
- [Moving lights and reveal sources](#moving-lights-and-reveal-sources)
- [Tuning the effect](#tuning-the-effect)
- [Dirty rectangles and performance](#dirty-rectangles-and-performance)
- [Common patterns](#common-patterns)
- [Troubleshooting](#troubleshooting)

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

The darkness reveal and the visible light glow are separate on purpose. A game can use either one by itself, or pair them together.

---

## The main classes

### `DirectRadialLight`

`DirectRadialLight` is a world-space direct drawing. It renders a bounded radial gradient using Skia.

Use it for visible light/glow:

```csharp
var torch = new DirectRadialLight(
    Color.FromArgb(180, 255, 190, 80),
    renderSurfaceHost,
    dungeonLayer,
    new PointF(520, 320),
    120f,
    "torch-01");
```

Important properties:

```csharp
CenterWorldPx
RadiusWorldPx
LightColor
Intensity
EffectiveIntensity
BlendMode
FlickerEnabled
FlickerAmount
FlickerRefreshHz
```

### `DirectLightLayer`

`DirectLightLayer` is a convenience owner for multiple `DirectRadialLight` instances.

It is **not** a `SceneLayer`. It simply keeps a list of lights and creates torch-style defaults.

```csharp
var lights = new DirectLightLayer(renderSurfaceHost, dungeonLayer);

var torch = lights.AddTorchLight(
    new PointF(520, 320),
    120f,
    nickname: "torch-01");
```

### `DirectDarknessOverlay`

`DirectDarknessOverlay` is a view-space direct drawing. It covers the target `View` with a semi-transparent color and cuts soft reveal circles through it.

```csharp
var darkness = new DirectDarknessOverlay(
    renderSurfaceHost,
    mainView,
    dungeonLayer,
    "dungeon-darkness");
```

The `projectionLayer` argument tells the overlay which scene layer should be used to convert world-space reveal points into screen-space.

For most games, use the main gameplay layer.

---

## Basic torch light

A torch glow by itself looks like a soft warm circle drawn over the scene.

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;

var lights = new DirectLightLayer(renderSurfaceHost, dungeonLayer);

var torch = lights.AddTorchLight(
    centerWorldPx: new PointF(520, 320),
    radiusWorldPx: 120f,
    nickname: "torch-01");

torch.FlickerEnabled = true;
torch.FlickerAmount = 0.10f;
torch.FlickerRefreshHz = 12;
torch.Intensity = 0.85f;
```

What you should see:

- a warm amber glow centered at world pixel `(520, 320)`
- a bright center
- a soft fade toward the edge
- subtle flicker if `FlickerEnabled` is true

On a bright scene this may look subtle. On a dark scene it should be obvious.

---

## Darkness with automatic torch reveal

The most common pairing is:

```text
DirectRadialLight = visible warm glow
DirectDarknessOverlay = darkens the screen and reveals around the light
```

```csharp
using System.Drawing;
using Gondwana.Drawing.Direct;

var lights = new DirectLightLayer(renderSurfaceHost, dungeonLayer);

var torch = lights.AddTorchLight(
    centerWorldPx: new PointF(520, 320),
    radiusWorldPx: 120f,
    nickname: "torch-01");

torch.FlickerEnabled = true;
torch.FlickerAmount = 0.08f;
torch.FlickerRefreshHz = 12;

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
- intensity

Now, when this moves:

```csharp
torch.MoveTo(new PointF(600, 360));
```

both the visible glow and the reveal hole move together.

What you should see:

- the entire viewport becomes dark
- the area around the torch is visible
- the reveal has a soft falloff
- the torch glow appears inside/around the revealed area
- moving the torch moves both the glow and the visibility hole

---

## Tracking an entire light layer

If you want the darkness overlay to track all lights in a `DirectLightLayer`, use `TrackLightLayer`.

```csharp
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

---

## Manual reveal sources

You do not need a light to reveal darkness.

Manual reveal sources are useful for:

- player vision
- enemy vision
- stealth mechanics
- magic detection
- scripted reveals
- cutscene spotlighting

```csharp
var playerVision = darkness.AddRevealSource(
    centerWorldPx: playerWorldCenterPx,
    radiusWorldPx: 180f,
    nickname: "player-vision");
```

Move it manually during gameplay:

```csharp
playerVision.MoveTo(playerWorldCenterPx);
```

Manual reveal sources do not draw a warm glow. They only cut through the darkness overlay.

---

## Moving lights and reveal sources

A tracked light only needs to move the light itself:

```csharp
torch.MoveTo(playerWorldCenterPx);
```

A manual reveal source needs to be moved directly:

```csharp
playerVision.MoveTo(playerWorldCenterPx);
```

Changing radius also works:

```csharp
torch.SetRadius(160f);
playerVision.SetRadius(220f);
```

---

## Tuning the effect

### Darkness opacity

Controls how dark the overlay is.

```csharp
darkness.SetDarknessOpacity(190);
```

Suggested values:

| Value | Result |
|---:|---|
| `80` | light haze |
| `140` | dim scene |
| `190` | dungeon darkness |
| `220` | very dark |

### Inner clear radius

Controls how much of the reveal circle is fully clear before falloff begins.

```csharp
darkness.SetInnerClearRadiusRatio(0.20f);
```

Lower values make the reveal start fading almost immediately. Higher values create a larger clear center.

### Midpoint radius

Controls where the middle falloff stop occurs.

```csharp
darkness.SetMidpointRadiusRatio(0.62f);
```

Higher values make the reveal stay stronger farther from the center.

### Midpoint strength

Controls how strong the reveal is at the midpoint.

```csharp
darkness.SetMidpointStrength(0.45f);
```

Higher values create a softer, wider reveal. Lower values make the edge fade more aggressively.

### Light radius versus reveal radius

When tracking a light, you can scale the reveal independently:

```csharp
darkness.TrackLight(
    torch,
    radiusScale: 1.25f,
    intensityScale: 1.0f);
```

This is useful because visible glow radius and gameplay visibility radius are not always the same thing.

---

## Dirty rectangles and performance

`DirectRadialLight` is bounded in world space.

That means its dirty area is the light's world bounds:

```text
center +/- radius
```

This works well with Gondwana's dirty-rectangle renderer because the light only affects a finite region.

`DirectDarknessOverlay` is different. It is view-sized.

When the darkness overlay or one of its reveal sources changes, it generally refreshes the full target viewport. This is intentional. The overlay covers the whole view, so the simplest correct behavior is to redraw the whole view overlay.

Performance guidance:

- A few torch lights are fine.
- Flicker at `8` to `15` Hz usually looks good.
- Avoid making every light flicker at full frame rate.
- A full-view darkness overlay is more expensive than a small bounded light.
- GPU-backed rendering is the natural long-term home for large animated overlays.
- Bitmap rendering can still handle this, but full-view effects should be used thoughtfully.

---

## Common patterns

### Player-held torch

```csharp
var lights = new DirectLightLayer(renderSurfaceHost, dungeonLayer);

var playerTorch = lights.AddTorchLight(
    playerWorldCenterPx,
    150f,
    nickname: "player-torch");

playerTorch.FlickerEnabled = true;

var darkness = new DirectDarknessOverlay(renderSurfaceHost, mainView, dungeonLayer)
    .SetDarknessOpacity(200);

darkness.TrackLight(playerTorch, radiusScale: 1.15f);

// update loop
playerTorch.MoveTo(playerWorldCenterPx);
```

### Player vision without visible glow

```csharp
var darkness = new DirectDarknessOverlay(renderSurfaceHost, mainView, dungeonLayer)
    .SetDarknessOpacity(185);

var vision = darkness.AddRevealSource(playerWorldCenterPx, 180f, "player-vision");

// update loop
vision.MoveTo(playerWorldCenterPx);
```

### Multiple static torches

```csharp
var lights = new DirectLightLayer(renderSurfaceHost, dungeonLayer);

var darkness = new DirectDarknessOverlay(renderSurfaceHost, mainView, dungeonLayer)
    .SetDarknessOpacity(210);

darkness.TrackLightLayer(lights, radiusScale: 1.10f);

lights.AddTorchLight(new PointF(256, 256), 120f, nickname: "torch-nw");
lights.AddTorchLight(new PointF(768, 256), 120f, nickname: "torch-ne");
lights.AddTorchLight(new PointF(512, 640), 160f, nickname: "torch-south");
```

### Dim magical reveal

```csharp
var magicSight = darkness.AddRevealSource(
    centerWorldPx: runeWorldCenterPx,
    radiusWorldPx: 240f,
    nickname: "rune-sight");

magicSight.Intensity = 0.45f;
```

This partially removes darkness instead of fully clearing it.

---

## Troubleshooting

### I added a torch but the scene is not dark

`DirectRadialLight` only draws the glow. Add `DirectDarknessOverlay` if you want the rest of the scene darkened.

### I added darkness but cannot see anything

Add at least one reveal source:

```csharp
darkness.AddRevealSource(playerWorldCenterPx, 180f);
```

or track a light:

```csharp
darkness.TrackLight(torch);
```

### The torch glow is visible but the reveal does not move

Make sure you are moving the tracked `DirectRadialLight`, not just a separate game object.

```csharp
torch.MoveTo(playerWorldCenterPx);
```

If you are using manual reveal sources, move the reveal source directly.

### The effect is too expensive

Try:

- reducing darkness usage to one overlay per view
- lowering `FlickerRefreshHz`
- disabling reveal intensity tracking for flickering lights
- reducing the number of animated lights
- using smaller radii
- testing with GPU-backed rendering

To disable intensity tracking:

```csharp
darkness.TrackLight(
    torch,
    radiusScale: 1.0f,
    intensityScale: 1.0f,
    trackIntensity: false);
```

The reveal will still follow the light's position and radius, but it will not pulse with flicker.

---

## Summary

Use `DirectRadialLight` when you want a visible glow.

Use `DirectDarknessOverlay` when you want the view darkened with soft visibility holes.

Use `TrackLight` or `TrackLightLayer` when you want the glow and reveal hole to stay synchronized automatically.

The system is deliberately DirectDrawing-based, modular, and renderer-friendly. It gives Gondwana a practical first lighting/darkness workflow without turning the engine into a full lighting engine before it needs to be one.
