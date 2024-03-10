
**Concepts**

* NonGeoDatasets
* GeoDatasets
* Transforms
* DataLoaders
* DataModules

***
## Datasets

- Numpy Arrays
- GeoTiffs

### GeoDatasets

These are datasets which are geoscience oriented. In many cases, this means datasets which keep track of data and meta-data. These are datasets which have values but also have important meta-data related to the coordinates and geospatial positioning. Something like xarray, rasterio or geopandas.

**GeoTiff**

```python
# save dataset
xds["name_of_variable"].rio.to_raster('path/to/file/file.tif')
```

**NetCDF**

```python
# save dataset
xds[“variable”].to_netcdf(“path/to/file/file.nc”)
```

- xrpatcher
- TorchGeo - [Quickie Tutorial](https://github.com/AMergy/intro2torchgeo/blob/main/notebooks/1_data_exploration.ipynb)
- Raster-Vision

### Non-GeoDatasets

These include all data types that we typically use in many standard ML scenarios. These include images for discrete data and numpy arrays for continuous data. These are datasets which have the values but do not keep the meta-data contained within the same dataset.

**Numpy Array**

```python
# convert to array
np_data: Array = xds[“variable”].values.astype(np.float32)

# save dataset to numpy array
np.save(“path/to/file/file.npy”, data)
```

**Generic Image**

```python
from imageio import imsave

# convert to image
image: Array = xds[“variable”].values.astype(np.uint8)

# save as image
imsave(save_path, image)
```

- JAX - Minimal Dataset and Dataloader in [Repo](https://github.com/HMUNACHI/nanodl/blob/main/nanodl/__src/utils/data.py)
- [jaxonloader](https://github.com/Artur-Galstyan/jaxonloader) | [hydrax](https://github.com/redhottensors/hydrax) | [jax-dataloader](https://github.com/BirkhoffG/jax-dataloader)
- Dataset and DataLoader for Coordinate-Based Data - [Merlin DataLoader](https://github.com/NVIDIA-Merlin/dataloader)
- Framework Agnostic - [mlx-data](https://github.com/ml-explore/mlx-data)
- PyTorch - [Torch.utils.data](https://pytorch.org/docs/stable/data.html)
- TensorFlow - [TensorFlow-Datasets](https://www.tensorflow.org/datasets)

***
## Transforms

These are transformations that happen on-the-fly as we load each item of our datasets. There is a lot

- Framework Agnostic (Numpy) - [Albumentations](https://albumentations.ai/)
- PyTorch - [TorchVision](https://pytorch.org/vision/stable/io.html#images) is probably the most well known library for transformations.
- Keras - [Keras Preprocessing Layers](https://keras.io/api/layers/preprocessing_layers/) | [KerasCV](https://keras.io/api/keras_cv/)
- TensorFlow 
- Jax - [PIX](https://dm-pix.readthedocs.io/en/latest/)

