* Scope: data I/O for klusters and kwik format
* Evolution of the current version
* Replace PyTables by h5py (more stable, simpler, better maintained)
* Full klusters <-> kwik conversion tools
* Clean and user-friendly API for common operations (e.g. cutting files)
* Full data access API, including out-of-core API
* Might use Cython or C/ctypes for speed
* Will evolve slower than phy, so we can afford build packages for all systems when needed

Package structure
-----------------

* **core**: data I/O API
* **datasets**: toy datasets in kwik or klusters format
* **ext**: external modules
* **stats**: kwik-specific implementation of statistical quantities (i.e., using out-of-core data access API)
* **utils**: various utility functions
