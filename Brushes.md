## Hierarchy



- `BaseBrushScript`
  - `BlocksBrushScript` purely exists to provide a vertex layout.
  - `EnvironmentBrushScript` purely exists to provide a vertex layout.
  - `PbrBrushScript` purely exists to provide a vertex layout.
  - `GeometryBrush`
    - `FlatGeometryBrush`
    - `HullBrush`
    - `MidpointPlusLifetimeSprayBrush`
    - `GeniusParticlesBrush` - camera aligned particles.    
    - `PrintableBrush`
    - `SliceBrush` gives each control point a quad whose normal is the direction of motion.
    - `SprayBrush`
    - `Square3DPrintBrush` generates a manifold, 3D printable "tube" with a rounded 
      square cross section.
    - `SquareBrush`
    - `TetraBrush`
    - `ThickGeometryBrush`
    - `TubeBrush`
      - `BubbleWandBrush`
  - `QuadStripBrush` - base class of brushes that draw flat ribbons of connected quads.
    - `QuadStripBrushDistanceUV`
    - `QuadStripBrushStretchUV`
    - `QuadStripUnitizedUVBrush`
  - `ParentBrush`  
    - `CandyCane`
    - `HolidayTree`
    - `PlaitBrush`
    - `SnowflakeBrush` illustrates 6-fold symmetry.
- `MasterBrush` holds geometry in progress.  It's used for both active stroke and the
  preview stroke, and handles decay of preview brush for certain brush types.  Typical
  use would push the geometry here down to the Unity mesh every frame. `ActiveStroke` 
  would be a better name.

## Notes on brushes.

### Coordinate Systems

From `BaseBrushScript`: 

```
// COORDINATE SYSTEMS
//
// Compared to the rest of Tilt Brush, BaseBrushScript and its subclasses
// use a simplified set of coordinate systems. Instead of Scene, Canvas,
// and Room, brushes only need to worry about their parent's local coordinate
// system and the coordinate system of the Pointer (the tool which is drawing
// the stroke). tldr: Local ~= Canvas and Pointer ~= Room.
//
// POINTER COORDINATES
//
// Brushes only care about the Pointer coordinate system for scale-invariance: a
// stroke drawn on a shrunk-down canvas should generate the same geometry as that
// same stroke drawn on an unscaled canvas. This is easy -- do everything in
// local space. However, we also want a way to independently alter the geometry
// density:
//
// - A long stroke drawn on a very scaled-down canvas would generate an
//   unnecessarily dense amount of geometry. Practically speaking, we want
//   geometry density to be specified in room space, not canvas space.
//
// - We want to be able to move strokes between canvases of different scales
//   without regenerating geometry. Or put another way, when redrawn in its new
//   canvas, the stroke should generate the same geometry.
//
// We do this by paying attention to the relative scale between Room (ie Pointer)
// and Canvas (ie Local).  If the user is a dinosaur relative to the canvas, the
// line density is lowered; if they are a mouse, the line density is increased.
//
// The suffix "_PS" indicates a distance or velocity measured in the pointer
// coordinate system. Lack of suffix implies the local coordinate system.
//
// TODO: we could probably simplify this so everything is in Canvas, by
// replacing everything relating to Pointer space with a "density" parameter.
// That's essentially how things work now, except "density" is encoded as
// 1/m_LastSpawnXf.scale -- which we assume never changes, even though the
// translation and rotation do change.
```

