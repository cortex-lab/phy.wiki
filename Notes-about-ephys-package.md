Overview of *phy*
-----------------

### What?

* **Goal**: propose a **unified Python-based framework to let electrophysiologists go from raw data to publication**, featuring:
    * interactive data visualization/exploration
    * automatic/semi-automatic/manual spike sorting
    * research on spike sorting algorithms
    * analysis of sorted data
    * publication-ready plotting
* **Target**: researchers in spike sorting algorithms, and experimentalists working with HD-MEA data (notably those already using klusters/klustakwik/MATLAB for data analysis).
* **Make our current spike sorting system future-proof** by using recent, well-maintained, robust open source tools and coding practices (IPython, Javascript libraries, GitHub, etc.), and by avoiding aging technologies (Qt).
* Ideally, we could have a prototype soon to sell this framework to institutions like the Allen Institute. There is no adopted data analysis framework yet, and this is the opportunity to propose something solid. Also, possibility to collaborate with open-ephys team.


### Why? 

* Simplify the workflow for HD-MEA data analysis.
    * **Today**: ndmanager, neuroscope, spikedetekt, klustakwik, klustaviewa, MATLAB = variety of file formats, software, programming languages, which makes the analysis process tedious, long, error-prone (especially while converting between file formats), and not reproducible.
    * **Future**: IPython notebook with kwiklib (data I/O) and phy (ephys package). Unified framework, single programming language, reproducibility with the IPython notebook.
    
* Let biologists move away from MATLAB to Python. If you still need to be convinced:
    * http://lorenabarba.com/blog/why-i-push-for-python/
    * http://metarabbit.wordpress.com/2013/10/18/why-python-is-better-than-matlab-for-scientific-software/
    * http://www.stat.washington.edu/~hoytak/blog/whypython.html
    * http://cyrille.rossant.net/why-using-python-for-scientific-computing/
    
* Let users be in control of their data.
    * **Today**: users are prisonners of our software. Need a new feature? We have to do it. We are the sole contributors.
    * **Future**: users are in full control of their data and analysis process. They have to invest time learning Python and phy, but they'll be able to do anything they want with their data. And they can contribute back to the project: users = contributors. I don't think the argument *"users don't know/want to program"* is valid: they're already using MATLAB for everything except spike sorting.
    * Possibility to conduct a [short survey](https://docs.google.com/forms/d/1Tdb6Wx_2dA3TS_VjGBSiD8NZIejH3kV-Rv4xskVy19I/viewform) for all of our current users? Basically asking them whether they'd appreciate to have more control on the spike sorting and data analysis processes, at the expense of having to write code instead of clicking buttons in a GUI.
    
* Make *our* lives easier.
    * This framework makes exploratory research for spike sorting much easier than with the current software. IPython is designed for exploratory research, but spikedetekt+klustakwik+klustaviewa is not.
    
* Opportunity to teach good programming practices (including git and Python) to people in the lab (see for example [Software Carpentry](http://software-carpentry.org/), there are [camps in London](http://hpcarcher.github.io/2014-09-16-imperial/)).
    
    
### Is this really needed? What's wrong with the current code base?

* The current software works fine and will continue to work for several years.
* **phy will not replace our current software before one year at least**.
* We'll continue to maintain KlustaSuite in the foreseable future.
* But the overall software suite is not *scalable*: as we get more and more, bigger and bigger data, the software suite is going to be the bottleneck. We'll need to do a lot of exploratory research, and the current software won't let us do that.
* 1-2 developers is not enough to maintain a sustainable software project of this scale -- we need more contributors, and the current codebase makes it really hard.
* Lot of dependencies ==> maintenance burden (especially regarding Pandas, PyTables, PyQt, all of these dependencies being dropped in phy).
* KlustaSuite not compatible with Python 3 ==> need to upgrade (like klusters)
* Idem with Qt4 ==> Qt5 (Qt5 available for a few years already).
* Users need to be in control of their data so that they don't depend on us exclusively.
* Need to adopt strong software engineering practices, as for existing EEG/MEG/MRI Python software (see below)


### Change of paradigm

* **Let biologists change from GUI thinking to programmatic thinking**
    * why? more powerful, flexible, customizable, maintainable, reproducible, etc.
    * it's done in MRI, MEG, EEG data already. electrophysiology needs to catch up
* 99% of the use-cases: interactive in the IPython notebook first (or CLI second). **No big GUI**! No File>Open, etc., just interactive stuff (like in MATLAB). GUIs for visualization only, not manipulation. There are rare exceptions, but the manipulation should be *minimal* (eg 2-3 buttons, example of KlustaViewa's wizard). 100% of the data manipulation must be doable with a programmatic API (scripting). GUI actions and keyboard shortcuts just for interactive viz + shortcuts to Python functions.


### Scope

* **In scope: everything related to electrophysiological data**
    * now: HD-MEA extracellular data, including raw data, LFP, spike sorting, etc.
    * later: intracellular possible if there are contributors
* Out of scope: stimulus generation, neuron simulation
* **No data I/O or file format specific code in that repo**. Data I/O in kwiklib or Neo exclusively 
    * what about probes? Should the PRB format be part of kwiklib or not?
* Similar to nipy (neuroimaging), MNE (MEEG), astropy (astrophysics data), biopython (genomics)...
* At first: focus on raw data visualization and spike sorting. The rest can come later.


### Contributors and target users

* At first, the framework should be developed primarily for us (CR, MH, SK), then for other people in the lab who are interested (internal project), finally for external users willing to contribute.
* Need to find power users and contributors experienced in (or willing to learn) Python.
* We may have the support of the Mozilla Science Lab through the [Interdisciplinary Programming](http://mozillascience.org/bringing-researchers-and-developers-together-a-call-for-proposals/) project ==> we might get a few occasional contributors from the general open source community (not scientists) on short, well-delimited sub-tasks.


### Advantages of using the IPython notebook

* IPython notebook as the main gateway to data analysis in the framework (but not mandatory).
* Enable easy parallel computing.
* Enable interactive visualization with Javascript visualization libraries.
* Enable reproducibility (keep track of all steps to go from raw data to a given figure).
* Enable distributed work (Python kernel and data on a remote server, rich client on the desktop ==> no need to move the data between servers!).
* Enable work on mobile devices (smartphones, tablets, chromebooks, etc.).
* Easy to integrate interactive widgets.
* Integration with Vispy (GPU-based visualization of big data).


Features
--------

### Data analysis

* filtering methods adapted to extracellular data
* spike detection methods
* wrappers to clustering methods in scikit-learn or scipy
* preprocessing methods (whitening, rescaling...)
* correlograms
* stats: ISI, PSTH
* cluster quality measures
* template matching

### Visualization

* multi raw signal viewer with vispy, supporting real-time
* N-D viewer with arbitrary GPU-based projections
* waveforms
* cross-correlograms within a pool of clusters


Dependencies
------------

* Try *very* hard to be **pure Python**, Cython in the *very* last resort only. The benefits of being pure Python are huge!
* Only mandatory dependency: NumPy
* Collection of mostly independent sub-packages, each subpackage depending on specific Python packages:
    * I/O stuff: kwiklib, neo, h5py
    * viz stuff: matplotlib, vispy
    * data analysis stuff: scipy, scikit-learn
    * interactive computing stuff: ipython
    * GUI stuff: ipython+vispy, Qt in the last resort
    * HPC stuff: pycuda/pyopencl, numba, numexpr
* **Forbidden dependencies**: pandas and PyTables (PITA...)


Packaging
---------

* Recommend **Anaconda** as Python (3) distribution, and use that for local dev...
* Create binary packages for kwiklib on binstar
* For the main ephys package, if it's pure Python, just recommend people to use the master version with git (and `python setupegg.py develop`)


Technical details
-----------------

* Need a special data structure that derives from ndarray, with special index labels (absolute/relative indexing)
* Decide common conventions, data structures, ontology for the objects (like in sklearn and skimage)
* Data type/units for spike times: int64 exclusively, in samples, for perfect precision. No floating point data type for spike times, or only convert at the last moment.
* Data structure for a spike train: int64 (N,)
* Data structure for spike trains: int64 (N, 2) (spike time, cluster index)
* Maybe provide a *Singleton* `Experiment` class (class-level method `Experiment.get_instance()`) for handling global variables in an interactive session (optional), like the current experiment's metadata, the frequency, etc.
* Otherwise, use native data structs as much as possible
* Prefer pure functions over classes as much as possible
* Favor IPython notebook interactive widgets (HTML, Javascript) over Qt widgets. When using Qt widgets, choose a decoupling model between the client process, and the kernel (using IPython).
* Advantages of browser widgets:
    * no Qt = less dependencies
    * compatible on all systems, always available on a computer
    * can work on tablets for free!
    * easier integration with the interactive IPython session
* **No custom threading/multiprocessing/socket stuff!** only use existing technologies (IPython)
* Color package (color maps, generation of n different colors, etc.) in vispy


Good practices
--------------

* set up github, pep8, flake, nose, travis CI, six (support py 2.6+, 3.3+), coveralls, target >90% code coverage (ask Eric Larson's help)
* if package `xxx`, put a `tests` folder inside (`xxx/tests`) with the unit tests of all modules
* need logging, maybe copy-paste IPython's configuration system (very good system)
* if possible, **develop in Python 3 on local dev machines!**
* first step: minimum viable product: skeleton, no core functionality, github fully configured, importable package
* then: contribution on pull requests exclusively, even for core developers
* **independent subpackages**
* discussions on issue tracker & mailing lists
* 2 mailing lists: user mailing list, and user mailing list
* 2 peer review for each PR before merging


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