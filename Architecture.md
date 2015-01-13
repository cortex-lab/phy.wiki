# Architecture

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

    """Full path to the .kwik file."""
    path



```


