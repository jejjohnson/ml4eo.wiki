Welcome to the ml4eo wiki!


```python

def preprocess(
    ds,
    min_lon: float= -66, max_lon: float=-54,
    min_lat: float = 32, max_lat: float=44,
    min_time: str = '2016-12-01', max_time: str='2018-02-01',
    ):
    return (
        ds.rename(longitude='lon', latitude='lat')
        .pipe(ocnval.validate_latlon)
        .pipe(ocnval.validate_time)
        .pipe(lambda d: d.where(
            (d.lon.load() >= min_lon) & (d.lon <= max_lon)
            & (d.lat.load() >= min_lat) & (d.lat <= max_lat)
            & (d.time.load() >= pd.to_datetime(min_time)) & (d.time <= pd.to_datetime(max_time))
            , drop=True,
        ))
        .assign(ssh = lambda d: d.sla_filtered + d.mdt - d.lwe)
        .pipe(ocnval.validate_ssh)
        .sortby('time')
        [['ssh']]
    )

```


Demo preprocessing with xarray preprocess function.

```Python

def run(
    input_dir: str = 'data/downloads/default',
    output_path: str = 'data/prepared/default.nc',
    min_lon: float= -65, max_lon: float=-55,
    min_lat: float = 33, max_lat: float=43,
    min_time: str = '2017-01-01', max_time: str='2018-01-01',
    _skip_val: bool = False,
):
    log.info("Starting")
    if not _skip_val:
      input_validation(input_dir=input_dir)

    partial_prepro = partial(
        preprocess,
        min_lon=min_lon, max_lon=max_lon,
        min_lat=min_lat, max_lat=max_lat,
        min_time=min_time, max_time=max_time
    )
    #  Curate
    ds = xr.open_mfdataset(
        Path(input_dir).glob('**/*.nc'),
        preprocess=partial_prepro,
        concat_dim='time',
        combine='nested', chunks='auto'
    )
    Path(output_path).parent.mkdir(exist_ok=True, parents=True)
    ds.load().sortby('time').to_netcdf(output_path)

    if not _skip_val:
      output_validation(
        output_path=output_path,
        min_lon=min_lon, max_lon=max_lon,
        min_lat=min_lat, max_lat=max_lat,
        min_time=min_time, max_time=max_time
      )


```

