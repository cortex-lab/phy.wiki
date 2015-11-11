# kill-kwik refactoring

This branch contains a significant refactoring of the code base. The goals are as follows:

* **Remove all code related to file formats**. We are planning to deprecate the HDF5-based Kwik format in the long run, because of many problems with HDF5 ([briefly described here](https://gist.github.com/rossant/1270854a15f3b918268c)). Removing all Kwik/HDF5 code from phy is a first step. **The library only accepts data under the form of NumPy-like arrays** (that can be memory-mapped), not files.

* **Propose an API instead of an application**. So far, phy provided both an API and an end-user application. Providing a single end-user application that fits everyone's needs is almost impossible. From now on, phy will only provide an API that can be used to create custom end-user applications. We'll also provide simple end-user applications (`phy spikesort`, `phy cluster-manual`, etc.) adapted to the most common use-cases in a separate library named `phy-contrib`. What that means is that **phy now targets developers and not end-users: it is a Python library for creating ephys data analysis applications**. To know if some code must live in `phy` or `phy-contrib`, ask yourself the question: "does this require a specific file format?". Yes: phy-contrib, No: phy.

* **Increase the quality of the code**. We're aiming for 100% code coverage, strict separation of concerns, modularity, extendability.

There are new dependencies:

* **dask**: deal with out-of-memory arrays seamlessly
* **joblib**: function memoization and cacheing
* **traitlets**: config system
* **ipyparallel**: parallel computing
* **click**: command-line interfaces

This document provides an overview of the code's architecture. It targets developers who want to write applications or plugins with phy's API, as well as potential contributors.

Many of the components described below are entirely generic, and only the last few are specific to ephys data analysis.

## Event system

**Separation of Concerns** (SoC) is implemented with a Pythonic and minimalistic event system (Observer system). Suppose an object `A` implements some `action()`. When this action occurs, another object `B` must call `post_action()`. The naive way of doing it would be to make `A` aware of `B` and call `post_action()` inside `action()`. However, this introduces a dependency between `A` and `B`, which goes against SoC.

phy solves this problem as follows. When `A.action()` is called, an event called `action` is raised. Other objects can subscribe to this event and do something as soon as the event is raised. This way, `A` doesn't need to know anything about `B` and SoC is respected.

This is implemented as follows:

```python
class A(EventEmitter):
    def action(self):
        # ...
        self.emit('action', param1, param2=value)

a = A()

@a.connect
def on_action(param1, param2=None):
    # do something
    pass
```

As you can see:

* The object `A` must derive from `phy.utils.event.EventEmitter`.
* You can just call `self.emit(event_name, *args, **kwargs)` to raise the event, without pre-declaring anything.
* You call `a.connect(callback)` to register a callback function when the event is raised. The name of the function must be `on_<event_name>`.

**Note that the order of the callback functions is respected when several callback functions are registered for a given event.**

The event system is used throughout the library. For example, the `select(cluster_ids, spike_ids)` event is raised by the manual clustering GUI when clusters are selected. Views can connect to this event to update themselves.

## Config system

We use `traitlets` for the config system, just like IPython. The config file's location is `~/.phy/phy_config.py`. This file must begin with `c = get_config()` (no import needed). Then, you can specify parameters with `c.SomeClass.some_param = value`.

We also have `Configurable` classes with trait properties with a type and default value. For example, spike detection parameters are defined like this.

Note: currently, there is no automatic loading of the parameters

## Plugin system

The **plugin system** allows users to customize many aspects of the library. There are several steps:

* Create a class that derives from `phy.utils.plugin.IPlugin` and implement one of the supported methods, for example `attach_to_cli(cli)`.
* Make sure the script is imported, for example by putting it in `~/.phy/plugins/` (all Python files there are automatically imported), or by specifying the path to the directory in the config file, `c.Plugins.dirs` list.
* Depending on the type of plugin, you may need to specify the list of plugins to use.

## CLI

phy provides a `phy` command-line script as an entry point. By default, it does nothing, however, subcommands can be created with plugins using the `click` library. Here is an example:

```python
import click
from phy import IPlugin

class SomePlugin(IPlugin):
    def attach_to_cli(self, cli):
        @cli.command()
        def hello(path):
            click.echo("Hello world!")
```

When the CLI `phy` is created, all plugins are loaded and their `attach_to_cli(cli)` methods are called. Here, we add a subcommand to the CLI, such that the following command works:

```bash
$ phy hello
Hello world!
```

This is how we implement `phy cluster-manual` and other commands in the `phy-contrib` library.

## GUI

`phy.gui` implements an entirely generic GUI system based on PyQt. A GUI is a QMainWindow that can contain docking widgets. The following features are implemented:

* Actions with global keyboard shortcuts
* Snippet system that allows the user to call any action by pressing `:` and typing a few keystrokes
* HTML-based widgets with seamless Python-Javascript communication
* GUI plugins (not done yet)
* menu bar (not done yet)

Again, this is just a convenient wrapper on top of PyQt.

The plugin system (currently implemented in phy-contrib, needs to be ported to phy) allows you to create GUI plugins (just a plugin with a `attach_to_gui(gui)` method), and activate individual plugins when creating a new `GUI`. In other words, to create a new GUI, you instantiate an empty generic GUI and you activate some plugins. For example, the manual clustering GUI is a generic GUI with a `ManualClustering` component and some visualization components (waveform view, feature view, etc.).

## VisPy-based plotting

`phy.plot` implements an entirely generic plotting interface with VisPy. [See this page for more details](VisPy Plot).

## Arrays

There are many array utilities in `phy.io.array`.

In `phy.io.context`, there is a `Context` class that represents an automatic pipeline context with:

* A temporary directory for the cache
* A handle to an ipyparallel client

It notably implements a `cache()` decorator for functions, as well as several serial or parallel `map()` functions. There is also built-in support for dask arrays: when you have a dask array, you can call a function `f` on every chunk and get a new dask array as output. This will use parallel computing if available. Intermediate results are passed through `.npy` files that are shared within the same network file system. The output is a dask array that reads data from the internal `.npy` files. This allows one to process huge arrays with little memory footprint.

A `Task` is a configurable class with a context.


## Automatic clustering

Currently there is just a wrapper for KlustaKwik2.

## Manual clustering

`phy.cluster.manual` implements the manual clustering logic:

* Merge, split logic
* Cluster group
* Undo stack (`History` class)
* Clustering-specific views: waveform view, trace view, feature view (not done yet), CCG view (not done yet)
* Cluster view

The `Wizard` is gone: it has been replaced by the cluster view. The cluster view is a sortable HTML table showing all clusters and various quantities like cluster quality. The table can be sorted along any column. There are functions to select the next or previous cluster in the list, according to the current sort order. The logic is implemented in Javascript with Python bindings.

There is also a `ManualClustering` class that can `attach(gui)` to enable manual clustering capabilities to a GUI. This adds the views, the actions, keyboard shortcuts, etc. There are two cluster views:

* Main cluster view.
* Similarity view: another table with the closest matches. This depends on the currently-selected clusters in the main cluster view.


## Spike detection

This is all implemented in `phy.traces`. There are individual and well-tested components for filtering, thresholding, finding connected components, extracting waveforms, performing PCA, obtaining features.

The spike detection pipeline itself is implemented in `SpikeDetector(Task)`. Mainly, there is a `set_metadata()` method to specify the probe information and the sampling rate, and a `detect(traces)` method to obtain spike times, masks, and waveforms in a traces array. This class can use parallel computing with ipyparallel (need to share the file system).

What has yet to be done is a `phy spikesort` command in `phy-contrib` that uses this to detect spikes in a `.kwik` or `.npy` file.

## Misc notes

* A generic pattern in the code is `B.attach(A)`. This is used to avoid class inheritance, which can sometimes lead to a poor design and smelling code. The idea is that you define a generic object `A` with some API (methods). Now suppose you want to create a particular instance of `A` that implements some custom behavior. What you might want to do is create a subclass, but this is tedious, overkill, and hard to extend. Instead, create a brand new class `B` that implements an `attach(a)` method. In this method, you can use `A`'s API to extend it. This notably allows you to attach several components to an instance. We use this pattern for the `GUI` class (example of the `ManualClustering` component).
