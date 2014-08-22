Roadmap
=======

Four work directions:

* maintaining the current software suite
* updating the kwik format and kwiklib
* building a modern data analysis framework in the IPython notebook
* improving our spike sorting algorithms


Current software suite
----------------------

* Maintain the current tools.
    * Help users on the mailing list.
    * Implement the minor fixes and improvements on the to-do list.
    
* Deal with the paper revision when the time comes!


File format
-----------

* Update kwiklib.
    * Improve the API.
    * Add complete conversion tools from/to klusters format.
    * Upgrade from PyTables to h5py.
    * [More information here](https://github.com/kwikteam/phy/wiki/Notes-about-the-new-kwiklib).
    
* Make a new version of the file format.
    * Implement sparse arrays.
    * Make the format more memory efficient (do not store waveforms and high-pass data by default).


Data analysis framework
-----------------------

* Start the *phy* project, an electrophysiology data analysis framework.
    * Unified Python package for the entire data analysis pipeline, from raw data to publication-ready figures, through spike sorting and spiking data analysis.
    * Foundations of the future of the KlustaSuite.
    * Designed for big data.
    * Efficient, user-friendly, flexible, extendable.
    * Following robust software engineering practices on GitHub to get high-quality software.
    * Try to get early users in the lab (possibility to conduct 1- or 2-day tutorials in London), and external contributors on GitHub.
    
* Write spike sorting visualization widgets with Vispy.
    * Features, waveforms, raw data, correlograms.
    * Can reuse some of the existing code (Galry).

* Write an interactive analysis framework in the IPython notebook with GUI widgets, d3.js, mpld3, Vispy.
    * Foundations of the future KlustaViewa: interactive widgets in the notebook for semi-automatic workflows (example of the wizard).

* [More information here](https://github.com/kwikteam/phy/wiki/Notes-about-ephys-package).


Spike sorting algorithms
------------------------

* Implement and test template matching.
    * Olivier Marre's student is implementing his fitting algorithm in Python and on the GPU. We can test it on our data.

* Implement a more efficient clustering algorithm: update KK, or try k-means or mean-shift.

* Building a basic framework should be given higher priority than testing new spike sorting algorithms: the framework will considerably facilitate exploratory research. Both can be done in parallel.


