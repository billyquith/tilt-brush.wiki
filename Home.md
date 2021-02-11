- [Pseudo Code](PseudoCode).
- About [Brushes](Brushes).

## Geometry

* Global transform helper: `App.ActiveCanvas.AsCanvas[your transform component] = your canvas-relative transform`
This works no matter where the transform component is in the hierarchy(edited)
* Add control points to `Stroke` and call `Recreate` to make geometry.

## User Brushes

In your Open Brush folder there will be a folder called 'Brushes'. You can create subfolders in that folder for your own user brushes. There is a `Brush.cfg` jspn file in which you have to specify a name, a guid, and the brush it is a variant of. You can then also add in a new main and normal texture if you want.