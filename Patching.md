

**Idea I**: Leave Native CRS

> We leave the native coordinate system as-is. We can hope that the ML method will be able to account for the weird inconsistencies. A similar code base is done with the 
* [Geo FNO](https://arxiv.org/abs/2207.05209)
* [Spherical CNNs](https://arxiv.org/abs/1801.10130)
* [Efficient Spherical CNNs](https://kagenova.com/research/) 
* [Efficient Generalized Spherical CNNs](https://paperswithcode.com/paper/efficient-generalized-spherical-cnns-1)
* [Fast Spherical Convolutions](https://blog.research.google/2023/10/scalable-spherical-cnns-for-scientific.html)
* 

***

**Idea II**: Reproject to approximate UTM CRS

> We choose a small enough patch size, we estimate the utm coordinates based on the center pixel, then we reproject the data based on that coordinate system.

```Python
xds_utm = xds.rio.reproject(xds.rio.estimate_utm_crs())
xds_utm.rio.crs
```


***

**Idea III**: Choose a general coordinate system.

> Here, we choose a generalized coordinate system like UTM or [Major-TOM](https://huggingface.co/Major-TOM). Then we create patches based on those grid points.

