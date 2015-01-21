## Opening files

```python
from phy.io import Kwik
from phy.html import sidebar

myfile = Kwik('myfile.kwik')
print(myfile)  # display some info about the file
sidebar(myfile)  # show the notebook sidebar with info about the file
```

## Showing views

```python
from phy.io import Kwik, Selector
from phy.html import clusters_widget
import phy.plot as plt

myfile = Kwik('myfile.kwik')
selector = Selector(myfile, shank=3)  # object that represents a selection of spikes
clusters_widget(myfile, selection=selector)  # display all clusters
plt.waveforms(myfile, selector=selector)  # display an interactive widget with the waveforms
selector.clusters = [4, 6]  # select two clusters, the waveforms view is automatically updated
```

## Launching a semi-automatic sorting session

```python
from phy.sorting import Wizard  # might need a better name
myfile = Kwik('myfile.kwik')
wizard = Wizard(file, shank=3)
wizard.start()
```

## Reader

`Kwik` is a structure with fields holding data about the experiment.
