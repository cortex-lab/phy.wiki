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


## Data

### Raw data

```
# With a Kwik file:
kwik = Kwik('myfile.kwik')  # possibly raw='data.dat'
data = kwik.traces(recording=0)  # memmapped numpy array
data = kwik.traces(recording='all')  # concatenated

# With just a raw data file:
data = read_dat('data.dat')
```

### Spike data

```
# With a Kwik file:
kwik = Kwik('myfile.kwik')
kwik.spike_times(recording=0)
kwik.spike_clusters(recording=0)
kwik.features(recording=0)  # ndarray (dense) or SparseCSR instance
kwik.probe  # MEA instance

wl = WaveformLoader(traces)
waveforms = wl.load_at(spike_times[selection])
features = pca(waveforms)
```
