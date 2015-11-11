# VisPy Plot

`phy.plot` contains a generic plotting system based on VisPy. The only reason why this subpackage exists in phy is that VisPy failed at providing a fast high-level plotting interface. This generic subpackage fixes this problem.

Compared to VisPy's plotting system, `phy.plot` is vastly simpler and faster, but also much more limited. These limitations are not a problem as far as phy is concerned. This system has been tailored for phy and might not be sufficient for other applications. However, it already enables many plotting use-cases.

This document describes `phy.plot`.

## Introduction

I've been using gloo for some time in my data analysis application, but this is difficult to maintain because of the need to deal with a lot of custom GLSL code. So I've been looking into a way to use a higher-level interface. The scene system in VisPy doesn't provide the performance I need, unfortunately, so I ended up writing my own system on top of gloo.

I came up with a very light alternative implementation of shader templating, transforms, visuals, "scene graph", and plotting interface. While the corresponding implementation in VisPy (visuals and scene) takes almost 25k lines, this new implementation only represents 3000 lines of code (with all tests included and 100% code coverage). Of course, the new system is much more limited, but it is also much faster (same speed as pure gloo).

In this post I'll describe the system and its limitations. Although it has been designed for my own use-cases, it may be also useful to others.


## Shader templating

I essentially use the `#include` shader preprocessor of VisPy. I write the vertex and fragment shaders of my visuals in a `glsl/` subfolder and I can reuse bits of GLSL easily.

To insert GLSL, I just use regexes and occasionally simple string replaces.


## Transforms

Like in VisPy, a Transform represents a transformation from one coordinate system to another, on both the CPU and the GPU. It implements two methods: `apply(data)` (CPU version with NumPy) and `glsl(var_name)` with returns a GLSL snippet string implementing that translation, where `var_name` is the name of the GLSL variable to transform. Examples of implemented transforms include `Translate`, `Scale`, `Range(from, to)` (maps a rectangular box into another box), `Subplot` (specific case of Range using a fixed grid), `Clip` (discard pixels outside of a box). It is easy to add new transforms.

Every transform comes with some parameters (for example, the amount of translation). This can be a string representing a GLSL variable identifier (for example, `u_translate`). Also, if you have something like a subplot, the transform can be parametrized by an attribute (e.g. `a_box_index`) which redirects every vertex to its corresponding subplot.

A TransformChain is a linear list of transforms. There is one and exactly one instance of `GPU()` in the chain, which represents the moment where the data is sent to the GPU. The transform chain also implements an `apply(data)` method that applies all transforms consecutively. GPU-side, it implements an `insert_glsl(vertex, fragment)` method that inserts all GLSL snippets consecutively in the vertex shader, like in:

```
vec2 temp = some_var;
temp = f(temp);
temp = g(temp);
...
gl_Position = temp;
```

This is inserted at the position of the special string `gl_Position = transform(some_var_name);` (detected with just a regex).  The fragment is required because of clipping, which occurs in the fragment shader (there is no name mangling, see limitations at the end of the post).

Having the full list of transforms allows you to do an inverse mapping for e.g. picking (not implemented yet).


## Visuals

A visual comes with a single gloo Program and a list of transforms. There is a single special variable that represents the data to be transformed. The list of transforms allows the visual to map the data from its original coordinate system to normalized device coordinates [-1, 1]^2.

A visual can attach itself to a canvas, which connects the adequate signals (draw, mouse, key, and so on).

Each visual implements a `set_data(...)` method where you take some high-level parameters and data and populates the visual's program (data baking). You can call `self.apply_cpu_transforms(data)` within `set_data()` in order to apply the CPU transforms to a NumPy array. Typically, data normalization is implemented like this.

A critical point is that the visual cannot build its program on its own, because the final gloo Program depends on how the visual is placed into the scene. This is specified when you attach the visual to the canvas. In other words, the full list of transforms of a visual is split into two parts:

* Intrinsic transforms: from data coordinates to NDC
* Extrinsic transforms: from NDC to some position in the scene (subplot, pan & zoom, etc.)

The canvas (actually, its interacts, see below) is responsible for the extrinsic transforms: when you attach the visual to the canvas, the extrinsic transforms are appended to the visual's transform chain, and the program is built. More specifically, this is handled by the canvas' interacts.


## Interact

An interact defines a list of extrinsic transforms (GPU-only transform chain), as well as mouse/key events that influence the parameters of the transform chain. An example of an interact is PanZoom. Others are Grid (NxM clipped subplots), Boxed (arbitrary positions of subplots with no clipping), Stacked (N plots vertically stacked with no clipping). You can easily define your own by reusing existing transforms.

Interacts can be attached to a canvas. The order of attachment matters (order of the transformations). For example, subplot & panzoom leads to a different UX than panzoom & subplot.

Visuals can only be attached to a canvas after all interacts have been attached to it. This is because a visual's program is built when it is attached, and you need to know the full list of extrinsic transforms from the interacts in order to build the program.


## Plot

There are several Canvas subclasses: `GridView`, `BoxedView`, `StackedView`. These come with the corresponding interacts pre-attached. They support a subplot syntax, like `c[1, 2].scatter(...)` which would create a new ScatterVisual with an additional `a_box_index` attribute equal to `(1, 2)`.When all subplots have been created, the visuals are built. Visuals of the same type (e.g. scatter) but belonging to different subplots are merged (their attribute arrays are vertically concatenated). Then, they are rendered in a single pass. This means that you can do a 100x100 grid of subplots with a high-level API and still get very high performance!

Currently, if you want to change the data dynamically, you need to reset the data of all visuals (there's no recompilation though). Currently, once a canvas has been created, you cannot change things like the type of subplot (grid, boxed, ...) or even the number of subplots. It should not be complicated to implement this though, because most of that complexity is already handled by gloo.

There are just three types of visuals currently:

* scatter (with different colors and sizes, and many types of antialiased markers),
* plot (multiple line plots rendered in batch),
* histograms (idem).

I plan to add low-quality, high performance text soon. It would also be straightforward to add images. Antialiased lines and text could be possible with more work.


## Current limitations

* 2D only: adding 3D is definitely possible but it would add more complexity.

* Linear transforms only: non-linear ones could be trivially added.

* No inverse transforms yet: I may add them soon.

* "Linear" scene graph: each visual comes with a linear chain of transforms. Arbitrary transform graphs aren't supported.

* There's nothing about DPI, document coordinate system, logical pixels, etc.

* No axes/ticks yet.

* Some memory optimizations are not easily possible: for example, if you use a single color for all points in a scatter plot, a big array with one color per vertex is generated. The reason is that when you implement a visual, you need to choose once for all the type of GLSL variable (attribute, uniform, texture), depending on the heterogeneity of the values, and you can't change it afterwards. So if you create a subplot where all points are red, and another one where all points have different colors, this only works if you chose to store colors in an attribute. Glumpy's behavior is smarter here.

* The structure of a scene is hard to change after initialization: programs are compiled at initialization and aren't supposed to be recompiled afterwards. It should be possible to change that without too much work. You'd just need to deattach everything and recreate the visuals. gloo will deal with this seamlessly.

* No name mangling: you need to ensure that you don't use the same GLSL variable names twice in order to avoid name conflicts. I've never encountered this problem in practice. Not bothering with this potential issue makes the implementation much simpler, because I can always assume that I have access to all GLSL variables defined in the vertex shader.

Since this system is driven by my own use-case, I didn't bother fixing these limitations. Nevertheless, despite these limitations, there are many types of plots that can be done.

The code is integrated into my application, but it is completely independent, and it could be released in a separate library at some point if other people request it.
