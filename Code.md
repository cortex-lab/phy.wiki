# Code structure

* **cluster**
    * manual
    * masked_em
* **config**: configuration system (copy from IPython?)
* **datasets**: toy artificial datasets, functions to easily retrieve classic test datasets (e.g. Ken's intra/extra package), that downloads from a github `data` repo in the organization (see vispy), or from existing data repos (like [CRCNS](https://crcns.org/))
* **electrode**: everything related to electrodes, probes and MEA
    * mea
* **ext**: external packages (six, etc.)
* **html**: tools for IPython notebook
* **html/static**: CSS, JS and HTML code
* **plot**: static/interactive data visualization routines
* **preprocess**: data preprocessing
    * filter
* **stats**: common statistical routines
    * pca
* **testing**: utility for testing (notably unit testing)
* **utils**: various common utilities
* **waveform**
    * align
    * component
    * detect
