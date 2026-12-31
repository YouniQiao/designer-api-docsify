# EllipticalMaskRadius (System API)

```TypeScript
type EllipticalMaskRadius = [
  number,
  number
]
```

Defines the radius of the elliptical mask, with values as ratios relative to the component's width and height.

Radius of the elliptical mask in the X-axis and Y-axis directions, in units of ratios relative to the component's width and height, respectively. Both values must be greater than 0. For example: [0.5, 1] indicates that the X-axis radius of the mask is half the component's width, and the Y-axis radius is equal to the component's height.

**Type:** [
  number,
  number
]

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-effectKit-type EllipticalMaskRadius = [  double,  double]--><!--Device-effectKit-type EllipticalMaskRadius = [  double,  double]-End-->

**System capability:** SystemCapability.Multimedia.Image.Core

**System API:** This is a system API.
