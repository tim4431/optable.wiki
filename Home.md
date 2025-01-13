This is a guide to using Optable!

A minimal example:


```python
r0=Ray(origin=[0, 0, 0], direction=[1, 0, 0])
m0 = Mirror([0, 0, 0]).RotZ(np.pi / 6)

rays = [r0]
components = [m0]

table = OpticalTable()
table.add_components(components)
table.ray_tracing(rays)
```
