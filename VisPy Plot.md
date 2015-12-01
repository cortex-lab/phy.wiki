# VisPy Plot

`phy.plot` contains an entirely generic plotting system based on VisPy. The only reason why this subpackage exists in phy is that, unfortunately, VisPy's plotting interface is too complex and far too slow. `phy.plot` is what `vispy.plot` should have been. A separate package that could be named `vispylab` or something might be released in the future.

Compared to VisPy's plotting system, `phy.plot` is vastly simpler and faster, but also much more limited. These limitations are not a problem as far as phy is concerned. This system has been tailored for phy and might not be sufficient for other applications. However, it already enables many plotting use-cases.

This document describes `phy.plot`.


## Introduction

Previously, `phy.plot` used gloo directly. This was efficient but difficult to maintain because of the need to deal with a lot of custom GLSL code for every view. Since the plotting system in VisPy is far too slow, I wrote a faster and simpler system directly on top of gloo.

I came up with a very light alternative implementation of shader templating, transforms, visuals, "scene graph", and plotting interface. While the corresponding implementation in VisPy (visuals and scene) takes almost 25,000 lines of code, this new implementation takes only 2,000 lines of code. Of course, the new system is much more limited, but it is also much faster (same speed as pure gloo).

In this post I'll describe the system and its limitations. Although it has been designed for my own use-cases, it may be also useful to others.


## Shader templating

I essentially use the `#include` shader preprocessor of VisPy. I write the vertex and fragment shaders of my visuals in a `glsl/` subfolder and I can reuse bits of GLSL easily.

To insert GLSL, I just use regexes and occasionally simple string replaces.


## Transforms

Like in VisPy, a `Transform` represents a transformation from one coordinate system to another, on both the CPU and the GPU. It implements two methods: `apply(data)` (CPU version with NumPy) and `glsl(var_name)` with returns a GLSL snippet string implementing that translation, where `var_name` is the name of the GLSL variable to transform. Examples of implemented transforms include `Translate`, `Scale`, `Range(from, to)` (maps a rectangular box into another box), `Subplot` (specific case of Range using a fixed grid), `Clip` (discard pixels outside of a box). It is easy to add new transforms.

Every transform comes with some parameters (for example, the amount of translation). This can be a string representing a GLSL variable identifier (for example, `u_translate`). Also, if you have something like a subplot, the transform can be parametrized by an attribute (e.g. `a_box_index`) which redirects every vertex to its corresponding subplot.

A `TransformChain` contains two linear lists of transforms, one for the CPU, one for the GPU. Concatenated, this represents a succession of transforms applied to the data array containing the vertex positions, from the original data coordinate system to normalized data coordinates `[-1, 1]^2`.

The `TransformChain` implements an `apply(data)` method that applies all transforms consecutively.


## GLSL inserter

A `GLSLInserter` is an object that can insert GLSL snippets into shaders. It implements `insert_vert(snippet, location)` and `insert_frag(snippet, location)` methods, where `location` can be:

* `header`: declaration of variables
* `before_transforms`: just before the transforms in the vertex shader
* `transforms`: where the GPU transforms are applied in the vertex shader
* `after_transforms`: just after the GPU transforms

There is also a `add_transform_chain(tc)` method, as well as `insert_into_shaders(vert, frag)`.

The GPU transforms of the transform chain are inserted at the position of the special string `gl_Position = transform(some_var_name);` (detected with just a regex):

```
vec2 temp = some_var;
temp = transform1(temp);
temp = transform2(temp);
...
gl_Position = temp;
```

Several transform chains can be added and the GPU transforms are all concatenated before the insertion into the vertex shader.

The clipping transform requires a special mechanism to insert a `discard` snippet in the fragment shader.


## Visuals

A `BaseVisual` comes with a single gloo `Program`, a `TransformChain`, and a `GLSLInserter`. The list of transforms allows the visual to map the data from its original coordinate system to normalized device coordinates [-1, 1]^2. Data normalization is specified in the CPU transforms of the `TransformChain`.

The class implements:

* `set_shader(name)`: `name` is the basename of `phy/plot/glsl/basename.vert|frag` files that contain the GLSL code.
* `set_primitive_type(t)`

This class must be derived in order to implement visuals. These methods need to be overriden:

* `validate(...)` (static): takes a set of keyword argument, validates them, and returns a validated dictionary of the data. This is the place where you ensure that all arrays have the right shape, etc.
* `vertex_count(...)` (static): return the number of vertices as a function of the data.
* `set_data(...)`: takes the set of keyword arguments and updates the visual's `program`. This first calls `validate()` so the data is always validated before GPU uploading. You can call `self.transforms.apply_cpu_transforms(data)` here when you want to normalize the data before uploading it to the GPU.

**Note**: A critical point is that the visual cannot build its program on its own, because the final gloo `Program` depends on how the visual is placed into the scene. In other words, when you add the visual to the canvas, another transform chain is appended to the visual (think about subplots for example). In other words, the full list of transforms of a visual is split into two parts:

* Intrinsic transforms: from data coordinates to NDC
* Extrinsic transforms: from NDC to some position in the scene (subplot, pan & zoom, etc.)

The canvas is responsible for the extrinsic transforms: when you add the visual to the canvas, the extrinsic transforms are appended to the visual's transform chain, and the program is built.


## Interact

An `Interact` defines a list of extrinsic transforms (GPU-only transform chain), as well as mouse/key events that influence the parameters of the transform chain. An example of an interact is `PanZoom`. Others are `Grid` (NxM clipped subplots, like in the feature view), `Boxed` (arbitrary positions of subplots with no clipping, like in the waveform view), `Stacked` (N plots vertically stacked with no clipping, like in the trace view). You can easily define your own interacts.

An `Interact` must override `update_program(program)` and `attach(canvas)`. The first method is called on the programs of all visuals when calling `interact.update()`.

Several interacts can be attached to a canvas. The order of attachment matters (order of the transformations). For example, subplot & panzoom leads to a different UX than panzoom & subplot.


## Canvas

A `BaseCanvas` has the following properties:

* `transforms`: a `TransformChain` instance representing the list of GPU transforms to apply after the visuals.
* `inserter`: used to insert snippets into visuals' shaders.
* `visuals`: list of visuals added to the canvas.

You can add a visual with `canvas.add_visual(visual)`. This method appends the canvas' `TransformChain` to the visual's `TransformChain` and builds the final shaders. The `Program` is built at that time.

**Note**: you can only call `visual.set_data(...)` **after** the visual has been added to the canvas, because `set_data(...)` requires `visual.program` which is built in `canvas.add_visual(visual)`.


## Plot

The plotting interface itself is implemented in `BaseView` which derives from `BaseCanvas`. The methods are as follows:

* `clear()`: reset the canvas.
* `plot()`: add a plot
* `scatter()`: add a scatter plot
* `hist()`: add a histogram
* `build()`: build all added visuals
* `with building():...`: context manager to call plotting methods. This just called `clear()` at the beginning and `build()` at the end.

You can do `canvas[i, j].plot(...)` etc. to add plots to subplots, as defined by the canvas' `TransformChain` and interacts. You can also just do `canvas.plot(..., box_index=(i, j))`.

**Note**: the most important feature of this interface is that all plots of the same type, for example all `scatter` visuals that have been added, are all concatenated together within the *same* visual (kind of collections system), even if they. So if you have a 10x10 subplot grid with scatter plots, a *single* `ScatterVisual` is added to the canvas. This leads to very high performance.

There are several Canvas subclasses: `GridView`, `BoxedView`, `StackedView`.

Currently, if you want to change the data dynamically, you need to rebuild the entire canvas. This implies a recompilation of the visuals, which is slow. This will be improved in the future.

A fast, low-quality text visual will be added soon. High-quality text and variable-width antialiased lines might be trickier to implement in this framework, and they're not a high priority at the moment.


## Current limitations

* 2D only: adding 3D is definitely possible but it would add more complexity.

* Linear transforms only: non-linear ones could be trivially added.

* No inverse transforms yet: I may add them soon.

* "Linear" scene graph: each visual comes with a linear chain of transforms. Arbitrary transform graphs aren't supported.

* There's nothing about DPI, document coordinate system, logical pixels, etc.

* No axes/ticks yet.

* Some memory optimizations are not easily possible: for example, if you use a single color for all points in a scatter plot, a big array with one color per vertex is generated. The reason is that when you implement a visual, you need to choose once for all the type of GLSL variable (attribute, uniform, texture), depending on the heterogeneity of the values, and you can't change it afterwards. So if you create a subplot where all points are red, and another one where all points have different colors, this only works if you chose to store colors in an attribute. Glumpy's behavior is smarter here.

* No possibility to efficiently update visuals' data dynamically. May be improved soon.

* No name mangling: you need to ensure that you don't use the same GLSL variable names twice in order to avoid name conflicts. I've never encountered this problem in practice. Not bothering with this potential issue makes the implementation much simpler, because I can always assume that I have access to all GLSL variables defined in the vertex shader.

Since this system is driven by phy's use-case, I didn't bother fixing these limitations. Nevertheless, despite these limitations, there are many types of plots that can be done.

`phy.plot` is completely standalone and could be released as an independent library in the future.
