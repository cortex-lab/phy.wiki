# Architecture

## Views

**Trait list/ndarray attributes need to change explicitely.**

Meaning no `class.mytrait[:] = ...` but `class.mytrait = ...`.

```
ClusterView(DOMWidget):
    # List of all displayed clusters.
    cluster_labels = NDArray()

    # List of cluster colors.
    cluster_colors = NDArray()

    # List of selected clusters.
    selected_clusters = NDArray()


FeatureView(DOMWidget):

    # List of cluster colors.
    cluster_colors = NDArray()

    # List of all displayed spikes.
    spike_labels = NDArray()

    # Spike cluster mapping.
    spike_clusters = NDArray()

    # List of selected spikes.
    selected_spikes = NDArray()
```


## Clustering

```
Clustering(object):
    # Spike cluster mapping.
    spike_clusters = NDArray()

    # List of all clusters.
    @property
    cluster_labels
    """Read-only, is cached when spike_clusters is updated."""

    def new_cluster_label()

    @property
    nclusters

    def merge(cluster_labels, to=None)
    """If to is None, use new_cluster_label()."""

    def split(spike_labels, to=None)
    """If to is None, use new_cluster_label()."""


Session(object):
"""Singleton class."""

    """Clustering instance."""
    clustering

    """Recording instance."""
    recording
```


## Data

```
Recording(object):
"""Hold data from a given ephys recording."""

    """Full path to the .kwik file."""
    file_path

    """Dictionary {shank_index: array}."""
    spike_times
    spike_clusters
    cluster_labels
    cluster_groups
    cluster_colors

    """Raw data, (nsamples_trace, nchannels_trace) memmapped array."""
    trace

    """LFP data, (nsamples_lfp, nchannels_lfp) memmapped array."""
    lfp

    """Dictionary {shank_index: [list_of_channels]}."""
    channels_map

    """Dictionary with all params used for spike sorting."""
    sorting_params

    """Dictionary {shank_index: memmapped array}."""
    features
    masks
    waveforms

```

* We can also try to compute features/waveforms on the fly from the raw data.


## Selector

An object that represents a selection of spikes.

```python
class Selector(object):

    spike_clusters  # spike ==> cluster mapping
    all_clusters # list of all clusters

    @property
    spikes  # can be set dynamically
    nspikes  # number of spikes in the selection

    nclusters_total  # total number of clusters
    nspikes_total  # total number of spikes

    @property
    clusters  # can be set dynamically
    nclusters  # number of clusters in the selection

    nspikes_max  # maximum number of spikes allowed in the selection

    def subset(self, proportion=None, nspikes=None)
    """Reduce the current selection and keep a given proportion or number of spikes."""

    def select_from(self, data)

```
