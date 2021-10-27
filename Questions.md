1. Rotation: using [scipy rotatation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.transform.Rotation.html)

is `r.as_euler('xyz', degrees=True)` a correct axis order?

2. Are the transformations in the recipe included in the final results position and rotation?
In cellpackgpu its optional, need to know in advance if you need to center all ingredient.