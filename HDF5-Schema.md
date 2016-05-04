
## Versions

### 0.2
Like 0.1, but **all** coordinates are given as (z,y,x) in real world units and volumes are stored in row-major format (i.e., z is the fastest running index). In particular, the dimensions of each volume are (depth, height, width) in pixels. To be consistent with this order, all locations and resolutions are given as (z,y,x). This eliminates the need to have an `axes` attribute, which now we don't have anymore.

Optionally, label volumes can have an `offset` attribute (z,y,x) that marks the beginning of the volume relative to the `raw` volume.

[Here](https://github.com/cremi/cremi_python) are example scripts to read/write this format.

### 0.1
As shown below. Datasets are stored in column-major format. Resolutions are given as (x,y,z). Only locations are stored as (z,y,x), because... oh, look! A three-headed monkey!

![BigCat HDF5 v0.1](https://raw.githubusercontent.com/wiki/saalfeldlab/bigcat/bigcat_hdf_example_v0.1.hdf.jpg)
(in contrast to screenshot, let's use the proper plural of axis: "axes")

Generated using the following example python script:

```python
#!/usr/bin/python

import h5py
import numpy as np

raw = np.zeros((100,100,10), dtype=np.uint8)
neuron_ids = np.zeros((100,100,10), dtype=np.uint64)
clefts = np.zeros((100,100,10), dtype=np.uint64)

synapse_ids = [ 0, 1, 2, 3 ]
presynaptic_site_ids = [ 4, 5, 6, 7 ]
postsynaptic_site_ids = [ 8, 9, 10, 11 ]
pre_post_partners = [ (4, 8), (5, 9), (6, 10), (7, 11) ]
comments = { 0 : "not a synapse?", 3 : "wicked...", 11 : "unsure" }

all_ids = synapse_ids + presynaptic_site_ids + postsynaptic_site_ids
all_types = [ "synapse" ] * len(synapse_ids) + [ "presynaptic_site" ] * len(presynaptic_site_ids) + [ "postsynaptic_site" ] * len(postsynaptic_site_ids)
all_locations = [ (0, 0, 0) for i in range(len(all_ids)) ]

h5file = h5py.File("bigcat_hdf_example_v0.1.hdf", "w")

h5file["/"].attrs["file_format"] = "0.1"

h5file.create_group("/volumes")

# raw data

h5file.create_dataset("/volumes/raw", data=raw)
h5file["/volumes/raw"].attrs["resolution"] = (4.0, 4.0, 40.0)
h5file["/volumes/raw"].attrs["axes"] = (0, 1, 2)
h5file["/volumes/raw"].attrs["comment"] = "v7"

# label data

h5file.create_group("/volumes/labels/")

h5file.create_dataset("/volumes/labels/neuron_ids", data=neuron_ids, compression="gzip")
h5file["/volumes/labels/neuron_ids"].attrs["resolution"] = (4.0, 4.0, 40.0)
h5file["/volumes/labels/neuron_ids"].attrs["axes"] = (0, 1, 2)
h5file["/volumes/labels/neuron_ids"].attrs["comment"] = "E046_DBock201602_rev20160328_seed0002.000700"

h5file.create_dataset("/volumes/labels/clefts", data=neuron_ids, compression="gzip")
h5file["/volumes/labels/clefts"].attrs["resolution"] = (4.0, 4.0, 40.0)
h5file["/volumes/labels/clefts"].attrs["axes"] = (0, 1, 2)
h5file["/volumes/labels/clefts"].attrs["comment"] = "julia_20160422"

# general annotation data

h5file.create_group("/annotations")

h5file.create_dataset("/annotations/ids", data=all_ids, dtype=np.uint64)
h5file.create_dataset("/annotations/types", data=all_types, dtype=h5py.special_dtype(vlen=unicode), compression="gzip")
h5file.create_dataset("/annotations/locations", data=all_locations, dtype=np.double)

h5file.create_group("/annotations/comments")

h5file.create_dataset("/annotations/comments/target_ids", data=comments.keys(), dtype=np.uint64)
h5file.create_dataset("/annotations/comments/comments", data=comments.values(), dtype=h5py.special_dtype(vlen=unicode))

# special annotation data, group name is annotation type

h5file.create_group("/annotations/presynaptic_site")
h5file.create_dataset("/annotations/presynaptic_site/partners", data=pre_post_partners, dtype=np.uint64)
```
