**Goal**: creating rich, interactive, Web-based graphical interfaces for scientific and data analysis applications.

## Features

### Distributed

In the Big Data era, datasets are massive and costly to transfer. Scientists are increasingly analyzing their data remotely. There is therefore a critical need for distributed data analysis and visualization platforms.

Deploying data analysis platforms on remote servers also enables users to access their data without installing heavy software components on their local machines.


### Scalable

Such platforms also need to support very large datasets (dealing with GBs or TBs of datasets is not uncommon nowadays). In particular, visualization technologies need to keep up with the amount of data available.


### Fast

Scientists frequently run analyses interactively. In effect, exploratory research requires frequent trials and errors, quick numerical experiments, and interactive visualization of intermediate results. All these tasks need to execute fast. The computer has to keep up with the flow of thoughts of the scientist, which is of the order of magnitude of the second.

This notably implies that interactive visualization technologies need to be fast, even in the presence of massive datasets.


## IPython/Jupyter notebook


## Breakdown of tasks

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