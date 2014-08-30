## Distributed, scalable, and fast interactive big data visualization in the IPython Jupyter notebook with WebGL

### Features

#### Distributed

Today's datasets are massive, and moving them is expensive. Therefore, scientists are increasingly analyzing their data remotely. There is consequently a critical need for *distributed* data analysis and visualization platforms.

Deploying data analysis platforms on remote servers also enables users to access their data without installing heavy software components on their local machines.


#### Scalable

Such platforms need to support very large datasets (dealing with GBs or TBs of datasets is not uncommon nowadays). In particular, visualization technologies need to keep up with the amount of data available.


#### Fast

Scientists frequently run analyses interactively. In effect, exploratory research requires trials and errors, quick numerical experiments, and interactive visualization of intermediate results. All of these tasks need to execute fast. The computer has to keep up with the flow of thoughts of the scientist, which is of the order of magnitude of the second.

This notably implies that interactive visualization technologies need to be fast, even in the presence of massive datasets.


### Project proposal

We propose to build the foundations of distributed, fast, and interactive data visualization platforms for massive datasets. We will rely on the IPython/Jupyter notebook, Vispy, and WebGL.

#### IPython/Jupyter notebook

The IPython/Jupyter notebook is an increasingly popular platform for data analysis and visualization. Based on Web technologies, it is designed from the ground up for remote and distributed computing. Originally created as an interactive interface to the Python scientific ecosystem, it now supports many other languages (Julia, R, Haskell, Ruby, etc.).

Since IPython 2.0, one can create interactive widgets in the notebook. These widgets can interact with the Python objects in real-time through a set of carefully-designed protocols and APIs.


#### Vispy

Vispy is a new data visualization library in Python based on OpenGL. It leverages the computational power of graphics processing units for visualizing massive datasets in real time.


#### WebGL

WebGL is a modern technology bringing hardware-accelerated visualization to the browser. It is supported by most recent browsers, including those on mobile devices. It can handle large datasets efficiently.


#### Proposal

In this project, we will bring all these technologies together. Our goal will be to provide scientists with a set of tools for creating distributed, fast, and interactive data visualization platforms in Python.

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


### Breakdown of tasks

This ambitious and challenging project can be broken down into a number of smaller tasks, that may be tackled by interested contributors with various skillsets.

* Creating an [IPython popup widget](https://github.com/ipython/ipython/issues/5549)
* Creating dockable IPython widgets that can be organized within a responsive grid layout ([example](http://layout.jquery-dev.com/index.cfm))
* Managing simultaneous client-side interactivity and server-side data fetching in the notebook
* Creating a WebGL offline backend for Vispy in the notebook ([possible starting point: proof of concept showing export of Python/Vispy visualization to JSON, and import in Javascript/WebGL](https://rawgit.com/vispy/experimental/master/cr_vispyjs/test.html))
* Creating a very light numpy.js library ([possible starting point](https://github.com/mikolalysenko/ndarray))
* Writing user interactivity routines in JavaScript ([Vispy issue](https://github.com/vispy/vispy/issues/131))
* Writing a light vispy.js library (gloo interface at first)
* Designing a MVC framework for data analysis in the IPython notebook, based on backbone.js
* Managing event loop integration in IPython notebook with Tornado for enabling server-powered animations in the notebook ([see this thread](http://mail.scipy.org/pipermail/ipython-dev/2014-August/014689.html))
* Creating IPython notebook widgets with support for binary WebSockets ([see this IPython PR](https://github.com/ipython/ipython/pull/6110))
* Creating IPython notebook widgets with communication-oriented rather than state-oriented protocols
* Exchanging data between Python and the browser: implementing multiple methods (base64, [PNG](https://github.com/vispy/vispy/issues/132), binary websockets)
* Improving the experimental VNC backend for Vispy the notebook
* Writing a linked brushing example with Vispy in the notebook, showing how to link widgets together
* Writing a multichannel signal viewer in the notebook with real-time server-side data fetching and client-side interactivity (panning and zooming)