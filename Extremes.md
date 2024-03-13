
### Resampling

> We need to choose the temporal frequency we wish to choose.

* [Example Resamplings](https://github.com/Timh37/projectESL/blob/main/projectESL/preprocessing.py#L12)

### Declustering

> We need to merge the observations.

* Method I - we take non-lapping blocks of the data to the minimum spatiotemporal resolution we accept by taking maximum values.
* Method II - we take a radius neighbors based approach on non-overlapping spatial regions at a desired temporal frequency.

**Examples**

* [Declustering Example - Heatwaves](https://github.com/nicrie/HWMId/blob/main/hwmid.py)
* 