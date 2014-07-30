Overview
--------

### What?

* **Goal**: propose a **single Python package to let electrophysiologists go from raw data to publication**
    * including interactive dataviz, spike sorting (automatic and manual), spike sorting research, data analysis, publication-ready plotting
* **Secondary goal**: let biologists move away from MATLAB...
* **Target**: experimentalists working with HD-MEA data, already using klusters or kwik. These users already use MATLAB so they do know how to program.

### Change of paradigm

* Associated goal: **let biologists change from GUI thinking to programmatic thinking**
    * why? more powerful, flexible, customizable, maintainable, reproducible, etc.
    * it's done in MRI, MEG, EEG data already. electrophysiology needs to catch up
* 99% of the use-cases: interactive in the IPython notebook first (or CLI second). **No big GUI**! No File>Open, etc., just interactive stuff (like in MATLAB). GUIs for visualization only, not manipulation. There are rare exceptions, but the manipulation should be *minimal* (eg 2-3 buttons, example of KlustaViewa's wizard). 100% of the data manipulation must be doable with a programmatic API (scripting). GUI actions and keyboard shortcuts just for interactive viz + shortcuts to Python functions.

### Scope

* **In scope: everything related to electrophysiological data**
    * Extracellular, including raw data, LFP, spike sorting, etc.
    * later: intracellular possible if there are contributors
    * much later: EEG? optical imaging? etc. if there are contributors, basically everything that is not brain imaging...
* Out of scope: stimulus generation, neuron simulation
* **No data I/O or file format specific code in that repo**! Data I/O in kwiklib or Neo exclusively 
    * what about probes? Should the PRB format be part of kwiklib or not?
* Similar to nipy (neuroimaging), MNE (MEEG), astropy (astrophysics data), biopython (genomics)...


### Contributors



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

* Try *very* hard to be **pure Python**, Cython in the *very* last resort only
  The benefits of being pure Python are huge!
* Only mandatory dependency: NumPy
* Collection of *independent* sub-packages, each subpackage depending on specific Python packages:
    * I/O stuff: kwiklib, neo, h5py
    * viz stuff: matplotlib, vispy
    * data analysis stuff: scipy, scikit-learn
    * interactive computing stuff: ipython
    * GUI stuff: pyqt (for SG), ipython+vispy (for CR)
    * HPC stuff: pycuda/pyopencl, numba, numexpr
* **Forbidden dependencies**: pandas and PyTables (PITA...)


Packaging
---------

* Recommend **Anaconda** as Python (3) distribution, and use that for local dev...
* Create binary packages for kwiklib on binstar
* For the main ephys package, if it's pure Python, just recommend people to use the master version with git (and `python setupegg.py develop`)


Technical details
-----------------

* Need for a special data structure that derives from ndarray, with special index labels (absolute/relative indexing)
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
* Color package (color maps, generation of n different colors, etc.) in vispy exclusively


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