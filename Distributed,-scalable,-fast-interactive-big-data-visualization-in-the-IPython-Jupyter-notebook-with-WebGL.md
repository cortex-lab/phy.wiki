## Features

### Distributed

In the Big Data era, datasets are massive and costly to transfer. Scientists are increasingly analyzing their data remotely. There is therefore a critical need for distributed data analysis and visualization platforms.

Deploying data analysis platforms on remote servers also enables users to access their data without installing heavy software components on their local machines.


### Scalable

Such platforms also need to support very large datasets (dealing with GBs or TBs of datasets is not uncommon nowadays). In particular, visualization technologies need to keep up with the amount of data available.


### Fast

Scientists frequently run analyses interactively. In effect, exploratory research requires frequent trials and errors, quick numerical experiments, and interactive visualization of intermediate results. All of these tasks need to execute fast. The computer has to keep up with the flow of thoughts of the scientist, which is of the order of magnitude of the second.

This notably implies that interactive visualization technologies need to be fast, even in the presence of massive datasets.


## Project proposal

We propose to build the foundations of platforms for distributed, fast, interactive visualization of massive datasets. We will rely on the IPython/Jupyter notebook, Vispy, and WebGL.

### IPython/Jupyter notebook

The IPython/Jupyter notebook is an increasingly popular platform for data analysis and visualization. Based on Web technologies, it is designed from the ground up for remote and distributed computing. Originally created as an interactive interface to the Python scientific ecosystem, it now supports many other languages (Julia, R, Haskell, Ruby, etc.).

Since IPython 2.0, one can create interactive widgets in the notebook. These widgets can interact with the Python objects in real-time through a set of carefully-designed protocols and APIs.


### Vispy

Vispy is a new data visualization library in Python based on OpenGL. It leverages the computational power of graphics processing units for visualizing massive datasets in real time.


### WebGL

WebGL is a modern technology bringing hardware-accelerated visualization to the browser. It is supported by most recent browsers, including those on mobile devices. It can handle large datasets efficiently.


### Proposal

In this project, we will bring all these technologies together. Our goal will be to provide scientists with a set of tools for creating distributed, fast, interactive data visualization platforms in Python.

Rather than creating new, innovative technology, the challenge will be to make many different technologies work together within a coherent, robust, and flexible framework. These technologies consist in programming languages, libraries, and protocols:

* Python
* Javascript
* WebGL
* GLSL shaders
* Vispy
* The IPython/Jupyter notebook, which itself relies on:
    * the Tornado server
    * WebSockets
    * backbone.js


## Breakdown of tasks

This ambitious and challenging project can be broken down into a number of smaller tasks, that may be tackled by interested contributors with various skillsets.

* IPython browser popup
* dockable widgets
* client-side interactivity & server-side data fetching in the notebook
* WebGL offline backend in the notebook
* light numpy.js
* user interactivity in JS
* vispy.js (gloo)
* MVC framework for data analysis
* event loop in IPython notebook/tornado for animations in the notebook
* widgets with binary websockets
* widgets with comm-oriented rather than state-oriented
* communicating data between Python and browser: multiple methods (base64, PNG, binary websockets)
* improve VNC backend
* linked brushing example with vispy in the notebook (showing how to link widgets)
* multichannel signal viewer in the notebook with server-side data fetching