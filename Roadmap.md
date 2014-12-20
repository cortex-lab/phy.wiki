Roadmap
=======

* This document describes the work to do within the next few months.
* [Read the CONTRIBUTE document before making any new code contribution](https://github.com/kwikteam/phy/blob/master/CONTRIBUTE.md).


## Overview

* There are four projects, not completely independent.
* Every project/subproject is led by either CR or MH.
* All contributions occur on GitHub:
    * discussions in issues or on [gitter](https://gitter.im/kwikteam)
    * specification documents on the wiki
    * code through PRs
* As detailled in the [CONTRIBUTE](https://github.com/kwikteam/phy/blob/master/CONTRIBUTE.md) document, every new line of code is reviewed by at least 2 people, including its author.


## [MH] Sparse matrices

Supporting sparse matrices is critical for scalability. 128 channels probes are probably the absolute maximum our current software/file format can handle. Larger electrodes will need sparse matrices.

Sparse matrices are required for:

* HDF5 files
* In-memory Python data structures (for example with scipy.sparse)
* VisPy visualization

### Overview

* Need to choose 1-3 appropriate [sparse structures](http://en.wikipedia.org/wiki/Sparse_matrix#Storing_a_sparse_matrix).
* Designing sparse structures is a matter of compromise. We gain memory space by losing some information.
* Setting masked data to 0 = the experimenter has to trust that there was no valuable information in the masked channels. In other words, the masking procedure needs to be absolutely reliable. Or, there could be a way to disable sparse matrices...
* For the features and waveforms, we may want to sort spikes by spatial contiguity rather than by chronological order. This will be more memory- and time- efficient.

### Technical details

* Implement them in a generic way in HDF5. For example, any group containing a `SPARSE_MATRIX='CSC'` attribute could represent a sparse matrix (by convention), with three child datasets called `val, row_ind, col_ptr`.
* We need generic Python <-> HDF5 efficient converters for sparse matrices. This can probably be made by getting/setting attributes of the [scipy.sparse](http://docs.scipy.org/doc/scipy-0.14.0/reference/sparse.html) structures.
* We have to make sure that all processing routines we'll do on our matrices can be done efficiently with `scipy.sparse` (i.e. without converting to dense matrices). For example, computing the similarity matrix, or loading N waveforms randomly chosen among the spikes in a given cluster.
* We need to implement VisPy visualization routines that handle those structures efficiently. For example, we'll have to ensure that waveforms can be uploaded in sparse format onto the GPU and can be directly decoded in the shaders.


## [CR] VisPy visuals

* Can be first developed exclusively with desktop OpenGL.
* Adaptation to WebGL can come later (there will be nothing to do basically, just testing and fixing potential bugs in the generic WebGL backend).

### Ephys data

* Trace viewer:
    * On-demand data loading.
    * Random-access (time dependent).
    * (low priority) Dynamic undersampling.
    * (low priority) Spikes and masks.
* Waveforms:
    * Arbitrary positioning.
    * Support sparse structures
* Multidimensional features viewer:
    * Support sparse structures.
    * Orthogonal projections.
    * (low priority) Arbitrary linear projections (CPU, maybe GPU later).
    * (low priority) Arbitrary non-linear projections (dimension reduction techniques with e.g. scikit-learn).
* (low priority) Template viewer (for template matching).

### Statistical data

* Pairwise correlograms.
* Similarity matrix:
    * Using VisPy colormap.
* (low priority) Raster plot.
* (low priority) Multiple PSTH.


## Python infrastructure and ephys data analysis

### [MH] Ephys data structures

* Representing time-dependent information in HDF5 and in Python data structures (in collaboration with JF, AP, and KG).

### [CR/MH] Analysis routines

* NumPy-based function computing all pairwise CCGs within a pool of neurons ([see this](http://nbviewer.ipython.org/github/kwikteam/experimental/blob/master/correlograms/pure_python.ipynb)).
* Similarity matrix.

Make sure these routines are optimized to the case when the clustering changes incrementally in a sorting session. Some data can be cached. Only clusters that have changed need to be recomputed. Multiple CPUs can be used using the IPython.parallel API.


### [CR] Generic data structures

[See this issue](https://github.com/kwikteam/phy/issues/26).

* Implement a convenient data structure to represent the current clustering.
* Implement an `IndexedArray` data structure: like a NumPy array, but with arbitrary indices.
* Implement data structures to store data depending on clusters (e.g. cluster colors) and pairs of clusters (e.g. similarity matrix and CCGs).


## IPython notebook interface

### [CR] WebGL backend

* Improve the WebGL backend ([see the issue](https://github.com/vispy/vispy/issues/607)).

### [CR/MH] Traitlets-based reactive MVC architecture

* Implement a generic IPython widget class that all visualization widgets will derive from. This class will expose specific trait attributes related to selected cluster and to the current clustering. Every widget must have the possibility to work independently from the rest. Linking different widgets could happen using traitlets `link()` function. [See this issue](https://github.com/kwikteam/phy/issues/27).
* Need to implement a ndarray traitlet.
* Implement the infrastructure to support undo/redo for actions influencing the clustering (merge, split, change groups).

The MVC framework offered by the IPython notebook (notably the traitlets architecture) has to be fully leveraged, so that we don't have to reinvent the wheel.

### [MH] Web interface

* (low priority) Experiment with popup IPython widgets ([here are some early tests](https://github.com/kwikteam/experimental/tree/master/ipynb_window) and the [issue here](https://github.com/kwikteam/phy/issues/22)).
* (low priority) Experiment with dynamic layout/docking libraries in JavaScript (see [the issue](https://github.com/kwikteam/phy/issues/21)).
* (low priority) Design a few UI controls:
    * Server-side file selector.
    * Various buttons.
* (low priority) Design a probe viewer in SVG. Allows users to visualize their probes (with shank names and channel numbers) in the notebook.
