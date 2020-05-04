This page details the explicit casts within the Geometry_oM. 
All of this has not been implemented as of now, but details a scope and the concept around what we would allow to cast and other ways to handle this.

## Primitives
|From\To       |Basis  |Cartesian|Plane   |Point   |Vector     |
|---           |-------|-------  |--------|--------|-----------|
|**Basis**     |       |Yes*     |-       |-       |-          |
|**Cartesian** |Yes    |         |Yes     |-       |-          |
|**Plane**     |-      |-        |        |-       |-          |
|**Point**     |-      |Yes**    |-       |        |-          |
|**Vector**    |-      |-        |-       |-       |           |
- `*` : Incorporate the same concept about representing orientation.
- `**` : Incorporate the same concept of spatial relation.
- `-` : Not Possible
- `Vector` : No other object is properly close to the concept of direction and magnitude.

`Plane` to `Cartesian` is not possible due to missing information, other convertions to `Cartesian` are justified due to full information about a part of the `Cartesian`

## Curves

|From\To       |Arc    |Circle |Ellipse |Line    |NurbsCurve |PolyCurve |Polyline  |
|---           |-------|-------|--------|--------|-----------|----------|----------|
|**Arc**       |       |*      |*       |-       |method     |Yes       |-         |
|**Circle**    |Yes    |       |Yes     |-       |method     |Yes       |-         |
|**Ellipse**   |*      |*      |        |-       |method     |Yes       |-         |
|**Line**      |-      |-      |-       |        |Yes        |Yes       |Yes       |
|**NurbsCurve**|Difficult|Difficult|Difficult|*  |           |Yes       |*         |
|**PolyCurve** |*      |*      |*       |*       |**         |          |*         |
|**Polyline**  |-      |-      |-       |*       |Yes        |Yes       |          |

- `*` : Possible after a minor check
- `**`: Could perhaps be done, but we do not have any method for it at all. <br /> (Except the special case where the `PolyCurve` is a `NurbsCurve`)
- `-` : Not Possible
- `method` : Conversion possible via a Convert method

## Surfaces

|From\To          |Extrusion|Loft   |NurbsSurface|Pipe    |PlanarSurface|PolySurface |
|---              |-------  |-------|--------    |--------|-----------  |----------  |
|**Extrusion**    |         |*      |method-     |*       |**           |Yes         |
|**Loft**         |**       |       |method-     |-       |**           |Yes         |
|**NurbsSurface** |*        |*      |            |-       |method-      |Yes         |
|**Pipe**         |*        |***    |***         |        |-            |Yes         |
|**PlanarSurface**|**       |method-|method-     |-       |             |Yes         |
|**PolySurface**  |*        |*      |*           |*       |*            |            |

- `*` minor check beforehand
- `**` Very special case with heavier tests
- `***` Unsure of possibility
- `-` : Not Possible
- `method-` would be a Convert method but is not implemented

Very little of this is implemented for Surfaces as of now, due to lack of use/need.