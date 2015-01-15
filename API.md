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
from phy.plot import waveform
waveform(myfile)  # display an interactive widget with the waveforms
```

## Launching a semi-automatic sorting session