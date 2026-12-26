# Cardan Universal Joint

A universal joint modelled in Autodesk Inventor. It connects two shafts that meet at an angle and passes rotation from one to the other.

![Isometric view](05-Cardan%20U-joints/images/isometric.png)

## Parts

| File | Description |
|---|---|
| `cad/ujoint.iam` | Main assembly |
| `cad/yoke.ipt` | Yoke with shaft bore and small cross-hole (about 24 mm diameter, 36 mm long) |
| `cad/cross_with_pins.ipt` | Cross and pins as used in the assembly |
| `cad/cross.ipt` | Cross on its own (about 13.4 mm across) |
| `cad/pin.ipt` | Pin on its own |
| `stl/` | STL meshes of the yoke, cross and pin |

## Views

| Side | Top | End |
|---|---|---|
| ![Front](05-Cardan%20U-joints/images/isometric-end.png) | ![Top](05-Cardan%20U-joints/images/top-view.png) | ![Right](05-Cardan%20U-joints/images/side-view.png) |

## How to open

1. Download the repository (**Code > Download ZIP**) and extract it.
2. Keep all files in `cad/` together.
3. Open `cad/ujoint.iam` in Autodesk Inventor.

## Engineering note

A single Cardan joint does not give constant velocity. With the input turning steadily, the output speeds up and slows down twice per revolution, and the variation grows with the shaft angle. Two joints, correctly phased and with equal angles, cancel this out.

## Possible improvements

- Dimensioned drawings with tolerances
- Stress analysis of the yoke and pins under torque
- Fit and clearance check before 3D printing
