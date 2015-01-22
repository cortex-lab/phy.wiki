# Architecture


* The `Clustering` class holds information about the spike -> cluster
  assignements, and provides facilities to modify the clustering (notably
  merge and split methods). It also implements an undo stack to undo/redo
  all clustering actions.

* The `Selector` class holds information about the current spike and cluster
  selection. It provides facilities to ensure that the number of selected
  spikes does not exceed a specified maximum value.

* The `ClusterMetadata` class holds metadata about the clusters, like
  the color and cluster group. The list of fields is extendable. This class
  also provides methodso to update these information.

* These classes need to communicate somehow, because the clustering changes
  regularly during an interactive sorting session. First, the structures
  holding clustering information are shared, because they hold *pointers*
  to the underlying data (namely, NumPy arrays and dictionaries). Second,
  a specific simple system has been designed to let these classes communicate
  which bits change. This is necessary for performance reasons: only a small
  part of the data may need to change after a given action, and it would be
  wasteful to update entire structures rather than just the part that changed.

  An `UpdateInfo` structure (deriving from dict) holds information about what
  exactly in a clustering has changed (added, updated, or deleted clusters,
  spikes which have been updated, etc.). How the information is changed
  is stored in the shared structures instead, not in this `UpdateInfo`
  structure.

  Methods that change the data need to return an `UpdateInfo` structure.

  All objects need to implement an `update(up)` method that updates them
  as a function of an `UpdateInfo` instance.


TODO:

* Session


```python

class UpdateInfo:
    description  # optional information about the update
    spikes  # all spikes affected by the update
    added  # added clusters
    deleted  # deleted clusters
    count_changed  # clusters that have a different count
    metadata_changed


class SortingSession:
    """High-level class providing all user-exposed actions."""

    global_history = GlobalHistory(clustering, cluster_metadata)

    def _clustering_updated(self, up):
        # Update the statistics.
        stats.update(up)

        # Update the selection accordingly.
        up_selector = selector.update(up)

        # Update the views.
        waveform_view.update(up_selector)

    def merge(clusters):

        # Merge and return an up object.
        up = clustering.merge(clusters)

        # Update the cluster metadata.
        cluster_metadata.update(up)

        # Save the action in the global stack.
        global_history.action(clustering, cluster_metadata)

        # Update all structures.
        self._clustering_updated(up)

    def move(clusters, group):
        up_meta = cluster_metadata.set(clusters, 'group', group)
        global_history.action(cluster_metadata)

    def undo():
        up = global_history.undo()
        self._clustering_updated(up)

    def redo():
        up = global_history.redo()
        self._clustering_updated(up)


    def start_wizard(self):
        pass

    def pause_wizard(self):
        pass

    def reset_wizard(self):
        pass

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
    masks

```
