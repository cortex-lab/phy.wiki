Overview of *phy*
-----------------

### What?

* Propose a **unified open source framework for electrophysiological data analysis**. This framework will integrate everything electrophysiologists need to go from raw data to publication, notably:
    * Interactive raw data visualization/exploration
    * Automatic/semi-automatic/manual spike sorting
    * Research on spike sorting algorithms
    * Post-spike-sorting analysis
    * Publication-ready plotting
* **Target audience**
    * Researchers in spike sorting
    * Experimentalists working with HD-MEA data (notably those already using klusters/klustakwik/MATLAB for data analysis)
* **Objective**: make our current spike sorting system future-proof by using recent, well-maintained, robust open source tools and coding practices (IPython, Javascript libraries, GitHub, etc.), and by avoiding aging technologies (Qt).
* We can start with the bare minimum (raw visualization + wrappers for our current spike sorting code base).
* Ideally, we could have a prototype soon to "sell" this framework to institutions like the Allen Institute. There is no adopted data analysis framework yet, and this is the opportunity to propose something solid. Also, possibility to collaborate with the *open-ephys* team.


### Why? 

* Simplify the workflow for HD-MEA data analysis.
    * **Today**: ndmanager, neuroscope, spikedetekt, klustakwik, klustaviewa, MATLAB = variety of file formats, software, programming languages, which makes the analysis process tedious, long, error-prone (especially while converting between file formats), and not reproducible.
    * **Future**: IPython notebook with kwiklib (data I/O) and phy (data analysis). Unified framework, single programming language, reproducibility with the IPython notebook.
    
* Let biologists move away from MATLAB to Python. If you still need to be convinced:
    * [Blog post by Lorena Barba](http://lorenabarba.com/blog/why-i-push-for-python/)
    * [Blog post by Luis Pedro Coelho]( http://metarabbit.wordpress.com/2013/10/18/why-python-is-better-than-matlab-for-scientific-software/)
    * [Blog post by Hoyt Koepke](http://www.stat.washington.edu/~hoytak/blog/whypython.html)
    * [Blog post by Almar Klein](http://www.pyzo.org/python_vs_matlab.html)
    
* Let users be in control of their data.
    * **Today**: users are prisoners of our software. Need a new feature? We have to do it. We are the sole contributors.
    * **Future**: users are in full control of their data and analysis process. They have to invest time learning Python, but they'll be able to do anything they want with their data. And they can contribute back to the project: users = contributors. Our users already know to program since they're already using MATLAB for everything but spike sorting.
    * Possibility to conduct a [short survey](https://docs.google.com/forms/d/1Tdb6Wx_2dA3TS_VjGBSiD8NZIejH3kV-Rv4xskVy19I/viewform) for all of our current users. Basically asking them whether they'd appreciate to have more control on the spike sorting and data analysis processes, at the expense of investing time learning Python.
    
* Make *our* lives easier.
    * This framework makes exploratory research for spike sorting much easier than with the current software. IPython is designed for exploratory research, but spikedetekt+klustakwik+klustaviewa is not.
    
* Opportunity to teach good programming practices (including git and Python) to people in the lab (see for example [Software Carpentry](http://software-carpentry.org/), there are [camps in London](http://hpcarcher.github.io/2014-09-16-imperial/)).
    
    
### Is this really needed? What's wrong with the current code base?

* The current software works fine and will continue to work for several years. We'll continue to maintain it in the foreseable future.
* **phy will not replace our current software before quite some time**: the two frameworks will coexist for a while. We can always backport some code from the new framework to the old one (example: moving from Galry to Vispy).
* Our current software suite is not *scalable*: as we get more and more, bigger and bigger data, our current framework will be the bottleneck. We'll need to do a lot of exploratory research, and the current software won't let us do that.
* 1-2 developers is not enough to maintain a sustainable software project of this scale -- we need more contributors, and the current codebase makes it really hard.
* Lot of dependencies ==> maintenance burden (especially regarding Pandas, PyTables, PyQt, all of these dependencies being dropped in phy).
* KlustaSuite is not compatible with Python 3 ==> we would have to upgrade it at some point (like klusters), unless we start the new framework (compatible with Python 2 and Python 3 from day 1).
* Idem with Qt4 ==> Qt5: Qt5 is available for a few years already, but the current KlustaSuite works with Qt4 only. The new framework won't use Qt at all.
* Users need to be in control of their data so that they don't depend on us exclusively.
* We need to adopt strong software engineering practices, as for existing EEG/MEG/MRI Python software (see below).


### Change of paradigm

* **Let biologists change from GUI thinking to programmatic thinking**. Instead of doing analyses in a big, monolithic, hardly maintainable GUI with a limited number of features, users will be in a MATLAB-like programming environment where they'll have full control on their data and analyses.
    * This is more powerful, flexible, customizable, maintainable, and reproducible.
    * This is already done in MRI, MEG, EEG research. Electrophysiology needs to catch up...
* Thanks to the IPython notebook, we *can* add light GUI elements (dropdown menus, sliders, buttons...) to control the data and the analyses. But those will merely be *user-friendly shortcuts* to command-line functions. 100% of the processes must be doable with a programmatic API. GUI widgets and keyboard shortcuts are just convenient wrappers to Python functions.


### Scope

* **In scope: everything related to electrophysiological data**
    * now: HD-MEA extracellular data, including raw data, LFP, spike sorting, etc.
    * later and with very low priority: intracellular possible, only if there are interested contributors.
* Out of scope: stimulus generation, neuron simulations.
* **No data I/O or file format specific code in that repo**. Data I/O in kwiklib or Neo exclusively.
* This will be similar to [*nipy*](http://nipy.org/nipy/stable/faq/why.html) in brain imaging, [*mne*](http://martinos.org/mne/stable/index.html) in MEG/EEG, [*astropy*](http://www.astropy.org/) in astrophysics, [biopython](http://biopython.org/wiki/Main_Page) in bioinformatics.
* At first: focus on raw data visualization and spike sorting. The rest can come later.


### Contributors and target users

* At first, the framework should be developed primarily *by us and for us* (CR, MH, SK), then for other people in the lab who are interested (internal project), and finally for external users willing to contribute.
* We need to find power users and contributors experienced in (or willing to learn) Python.
* We may have the support of the [Mozilla Science Lab](http://mozillascience.org/) through the [Interdisciplinary Programming](http://mozillascience.org/bringing-researchers-and-developers-together-a-call-for-proposals/) program ==> we might get a few occasional contributors from the general open source community (not scientists) on short, well-delimited sub-tasks.


### Advantages of using the IPython notebook

* [IPython notebook](http://ipython.org/notebook.html) will be the main gateway to data analysis in the framework (but it won't be mandatory).
* It allows for easy **parallel computing** (multi-core processors, multiple computers).
* It enables the creation of Web-based graphical controls (sliders, buttons, etc.) to interact with the data and analyses.
* It enables **fast, dynamic interactive visualization** with Javascript libraries ([mpld3](http://mpld3.github.io/), [d3.js](http://d3js.org/)) and [Vispy](vispy.org) (GPU-based visualization of big data).
* It leads to **reproducibility** (keep track of all steps to go from raw data to a given figure).
* It enables **distributed work** (Python kernel and data on a remote server, rich client on the desktop ==> no need to move the data between servers).
* It works out-of-the-box on **mobile devices** (smartphones, tablets, chromebooks). See also this [iPad app](https://itunes.apple.com/us/app/computable/id875056565?mt=8).
* The IPython notebook supports other languages than Python: Julia, MATLAB, R, Haskell, and many others.
* **Collaborative work** on the notebooks will be possible in the near future, notably in the context of the new [**Jupyter**](https://colaboratory.jupyter.org/welcome/) project. Google Research is involved in this project, and it should bring [IPython notebooks to Google Drive](http://googleresearch.blogspot.fr/2014/08/doing-data-science-with-colaboratory.html).
* As part of the same project, it will be possible to run an entire Python distribution (with NumPy, Vispy, matplotlib, etc.) *entirely in the Chrome browser*, with zero installation. In other words, analyzing data and running a spike sorting session may require nothing else than the Chrome browser.


Features
--------

### Data analysis

* Filtering methods adapted to extracellular data
* Spike detection methods
* Wrappers to clustering methods in scikit-learn or scipy
* Custom clustering methods (Python version of klustakwik? or other...)
* Preprocessing methods (whitening, rescaling...)
* Correlograms (in Python, C, Cython, or OpenCL)
* Statistics: ISI, PSTH, etc.
* Cluster quality measures
* Template matching


### Visualization

* Raw data visualization with Vispy, possibly real-time ([example here](https://github.com/vispy/vispy/blob/master/examples/demo/gloo/realtime_signals.py))
* Visualization of high-dimensional data with arbitrary projections ([demo here with Vispy](https://github.com/vispy/vispy/blob/master/examples/demo/gloo/ndscatter.py))
* Waveforms
* Cross-correlograms within a pool of clusters


Dependencies
------------

* Try hard to be **pure Python**, Cython in the *very* last resort. The benefits of being pure Python are huge: distributing and installing the package is *considerably* simpler.
* Only mandatory dependency: NumPy
* Collection of mostly **independent subpackages**, each subpackage depending on specific Python libraries:
    * Data I/O: kwiklib, [neo](neuralensemble.org/neo/), h5py
    * Visualization: matplotlib, mpld3, Vispy
    * Data analysis: SciPy, scikit-learn
    * Interactive computing: IPython
    * GUI: IPython
    * HPC: PyCUDA/PyOpenCL, Numba, Numexpr, [Blaze](http://blaze.pydata.org/docs/latest/index.html)
* **Forbidden dependencies**: Pandas, PyTables, Qt (most reported issues and bugs come from these dependencies). We'll replace:
    * Pandas by a single class deriving from `ndarray` in NumPy (supporting arbitrary indexing along the first axis),
    * PyTables by h5py (lighter, easier to use),
    * Qt by IPython.


Packaging
---------

* We'll only actively support the [**Anaconda**](https://store.continuum.io/cshop/anaconda/) distribution. Other Python distributions will probably work fine, but we'll encourage users to use Anaconda.
* For **local development**, we'll use Anaconda 2 with Python 3.4.
* For **automated testing**, we'll use Python 2.6+ and Python 3.3+.
* We'll create binary packages for kwiklib or *phy* on [**binstar**](https://binstar.org/) if they're not pure Python.
* For the main *phy* package, if it's pure Python, we'll recommend people to use the master version with Git (and put it in the Python path, with an easy command lke `python make dev` to do that reliably on all platforms).


Technical details
-----------------

* Need a special data structure that derives from ndarray, with special index labels (absolute/relative indexing)
* Decide common conventions, data structures, ontology for the objects (like in sklearn and skimage)
* Data type/units for spike times: int64 exclusively, in samples, for perfect precision. No floating point data type for spike times, and convert at the last moment only.
* Data structure for a single spike train: int64 (N,)
* Data structure for spike trains: int64 (N, 2) (spike time, cluster index)
* Maybe provide a *Singleton* `Experiment` class (class-level method `Experiment.get_instance()`) for handling global variables in an interactive session (optional), like the current experiment's metadata, the frequency, etc.
* Otherwise, use native data structs as much as possible
* Prefer pure functions over classes as much as possible
* **No custom threading/multiprocessing/socket stuff**: use only existing code (IPython)


Good practices
--------------

* Set up GitHub, pep8, flake, nose, travis CI, six (support py 2.6+, 3.3+), coveralls, target >90% code coverage (ask Eric Larson's help to boostrap the repository).
* Testing: for package `xxx`, put a `tests` folder inside (`xxx/tests`) with the unit tests of all modules.
* Use IPython's configuration system.
* The first step will be to set up the repository and have an importable (mock) package
* Then, contributions with Pull Requests exclusively, discussions on GitHub issues and on the dev mailing list.
* Set up two mailing lists on Google Groups: user mailing list, and dev mailing list.
* Set up a dev chat room on [Gitter](https://gitter.im).
* 2 peer review for each PR before merging.


Subpackages
-----------

* **config**: configuration system (copy from IPython?)
* **datasets**: toy artificial datasets, functions to easily retrieve classic test datasets (e.g. Ken's intra/extra package), that downloads from a github `data` repo in the organization (see vispy), or from existing data repos (like [CRCNS](https://crcns.org/))
* **electrode**: everything related to electrodes, probes and MEA
* **ext**: external packages (six, etc.)
* **extracellular**: routines related to voltage data (including spike detection, spike extraction, spike alignment...)
* **html**: tools for IPython notebook
* **html/static**: CSS, JS and HTML code
* **plot**: static/interactive data visualization routines
* **preprocess**: data preprocessing
* **qt**: everything Qt-related
* **spike**: routines related to spike data (features, correlograms, ISI, template matching?)
* **stats**: common statistical routines (PCA, etc.)
* **testing**: utility for testing (notably unit testing)
* **utils**: various common utilities 

(taking inspiration from [IPython](https://github.com/ipython/ipython/tree/master/IPython), [vispy](https://github.com/vispy/vispy/tree/master/vispy), [klustaviewa](https://github.com/klusta-team/klustaviewa/tree/kwik/klustaviewa), [sklearn](https://github.com/scikit-learn/scikit-learn/tree/master/sklearn))