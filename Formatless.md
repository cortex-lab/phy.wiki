# Formatless library

phy is an ephys data analysis library. It should just do analysis and processing and do it well. Trying to create Yet Another Universal Format is extremely difficult and moves us away from the main goal of the library: scaling spike sorting to thousands of channels. Therefore, we propose to adapt the existing workflow and data format and move to a "formatless" library.

Here would be the end-user workflow:

Create a new directory and put your input data files (can be symlinks)

```
raw1.dat
raw2.dat
```

Then create a `params.prm` (**note the new `output` field**):

```python
# Name of the probe, or path to a .prb file.
prb_file = '1x32_buzsaki'  # each channel has a unique id: 0, 1, 2...

# OR
probe = {
    adjacency = [],
    geometry = {3: [x, y]...}
}

# Traces parameters
traces = dict(
    raw_data_files=['raw1.dat', 'raw2.dat'],  # relative paths
    n_channels=32,  # only needed for .dat
    channel_site=[(3, 7),  # column 3 = channel_id 7
                  (4, 9),  # column 4 = channel_id 9
                  ...      # missing columns are discarded during processing
                 ],
    offsets=[0., 12345.],  # the offset of each data file, in seconds
    dtype='int16',
    sample_rate=20000,  # in Hz
    voltage_gain=10.,  # Note: this is currently unused: remove?
)

spikedetekt = dict(
    filter_low=500.,
    ...

    # Data arrays to export.
    output = dict(
        spike_times='spike_times.npy',
    )

)

klustakwik2 = dict(
    num_starting_clusters=100,
    ...

    # Data arrays to export.
    output = dict(
        spike_clusters='spike_clusters.npy',
        cluster_masks='cluster_masks.npy',
    )

)
```

Now, type:

```
phy spikesort params.prm
```

This will spike sort the specified raw data files, using the specified channels.

phy will create a `.phy` subdirectory and cache intermediate steps there. If the process is stopped at any moment, it will continue where it stopped the next time it is launched again.

**There is no support for multiple channel groups or multiple recordings at this point.** phy just makes one run of the pipeline, and everything is saved into `.phy`. If the user wants to make several runs, they create different folders (using relative paths for raw data files). Same thing for multiple clusterings. This will make the code *vastly* simpler, and parallel processing of multiple channel groups becomes trivial. We can provide a command-line option to make this process automatic and transparent to the user.

**At the end of the process, the data arrays identified in the `output` dictionary will be exported automatically, in the format determined by the file extension.**

Supported arrays (only the names in bold are activated by default):

* **`spike_times`** (in seconds): one time per spike
* **`spike_clusters`** (integers): one cluster_id per spike
* **`mean_waveforms`** (float): one row per cluster (sorted by increasing order), noise channels are zero
* `raw_waveforms` (float32): one row per spike
* `filtered_waveforms` (float32): one row per spike
* `features` (float32): one row per spike
* `low_pass` (float32)
* `high_pass` (float32)

Supported extensions:

* `.npy`
* `.txt`
* `.mat`
* ...

> **Note**. We could also support the `.kwik` format as output; however I would advise against it for several reasons:

> * We want to deprecate Kwik in favor of individual array files.
* Kwik is not a format like the others, since it gathers many arrays and metadata in a single file. We can't support it like the other formats without making the code much more complex.

> What we can do is offer a `phy create-kwik` function that takes a `.prm` and individual arrays as input, for those who have existing pipelines based on Kwik files.

All data arrays can be exported at any time *after* processing, using:

```
phy export spike_times -o spike_times.npy  # just a copy or conversion
phy export cluster_quality -o quality.npy  # computed on-the-fly from the internally-cached features
```

`phy export` may either convert arrays in the internal cache to an output format, or compute some statistics on-the-fly from the internal cache and export them to a specified format.

Overall, this process means that:

* phy can be seen as a black box that takes raw data as input and returns spike times/clusters as output.
* Our users are in control of the data formats for both the input (.dat, .ns5, all Neo formats, etc.) and the output (npy, mat, txt, kwik).
* phy can be more easily integrated into an existing post-sorting pipeline (e.g. based on MATLAB).
* Changing the format of the internal cache is not a problem because it is not exposed directly to the user; what matters is that the `phy export` function continues to work.
* Users can choose what part of the data they need. By default, only small arrays are exported.
