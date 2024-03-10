A small list of resources when thinking about data structures for EO data

**General Tutorials**

* [Data Carpentry ](https://datacarpentry.org/organization-geospatial/instructor/index.html)- [Rasters](https://datacarpentry.org/organization-geospatial/instructor/01-intro-raster-data.html) | [Vectors](https://datacarpentry.org/organization-geospatial/instructor/02-intro-vector-data.html) | [Coordinate Reference Systems](https://datacarpentry.org/organization-geospatial/instructor/03-crs.html)
* (General Introduction)[https://openeo.org/documentation/1.0/datacubes.html#datacubes]
* [Xarray DataStructures Tutorial](https://tutorial.xarray.dev/fundamentals/01_data_structures.html)

***

### [COG](https://guide.cloudnativegeo.org/)



> Below are a list of python packages that are specifically designed to handle said data structures.

### Point Data

* pandas
* xarray

### Vector Data

* geopandas

### Rasters

* rasterio
* xarray

### Raster <——> Vector

* gdf 2 xr.Dataset - [GeoCube StackOverFlow](https://gis.stackexchange.com/questions/305135/how-to-convert-vector-format-geopackage-shapefile-to-raster-format-geotiff)
* GeoDataFrame 2 xr.Dataset - [GeoCube Docs](https://corteva.github.io/geocube/stable/examples/vectorize.html)
* Grid 2 Polygon 2 Raster - [GeoCube - StackOverFlow](https://gis.stackexchange.com/questions/322589/rasterizing-polygon-grid-in-python-geopandas-rasterio)
* Multiple Polygons 2 Raster - [GeoCube StackOverFlow](https://gis.stackexchange.com/questions/348064/rasterising-multiple-shapefiles-into-a-single-raster)