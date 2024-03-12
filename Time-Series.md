
## **Analysis**

* [Autoregressive Models for time series](https://python.plainenglish.io/exploring-autoregressive-ar-models-techniques-for-effective-time-series-analysis-c90abcca2266)
* [Time Series & Stationarity](https://python.plainenglish.io/time-series-analysis-mastering-the-concepts-of-stationarity-c9fc489893cf)


## **Cross Validation**

* [CV 4 Time Series](https://python.plainenglish.io/cross-validation-techniques-for-time-series-data-d1ad7a3a680b)
* [Google Search Results](https://www.google.com/search?sca_esv=7477cf2eeab98e7f&sxsrf=ACQVn09toVoBThTlPRoOMLizqZnMwO9cog:1710073070836&q=time+series+split&tbm=isch&source=lnms&sa=X&ved=2ahUKEwiz8LTP1umEAxVpgP0HHTiQD08Q0pQJegQIEBAB&biw=1209&bih=686&dpr=2.5)

## **Software**

* [sktime](https://www.sktime.net/en/stable/index.html)
* [skforecast](https://joaquinamatrodrigo.github.io/skforecast/0.9.1/index.html)
* [feature-engine](https://feature-engine.trainindata.com/en/latest/user_guide/creation/CyclicalFeatures.html)

## Time Series Features

* Date-Decomposition -> Year, DOY, Season, Month, Day, Hour
* Min-Max Rescale -> [0,1], [-1,1]
* Cyclic Features (Sin, Cosine) - [skforecast](https://joaquinamatrodrigo.github.io/skforecast/0.9.1/faq/cyclical-features-time-series.html), [Blog - General Pandas Function](https://medium.com/@axelazara6/why-we-need-encoding-cyclical-features-79ecc3531232)
* B-Splines - [skforecast](https://joaquinamatrodrigo.github.io/skforecast/0.9.1/faq/cyclical-features-time-series.html)
* Radial Basis Functions - [skforecast](https://joaquinamatrodrigo.github.io/skforecast/0.9.1/faq/cyclical-features-time-series.html)
* Fourier Decomposition - [stribor](https://github.com/mbilos/stribor/blob/master/stribor/net/time_net.py#L45)
* Sinusoidal Positional Embeddings
* [Kernels](https://github.com/ant-research/nonstationary-time-aware-kernelized-attention)

## PseudoCode

#### Validate Time Series

- [Decode Time - StackOverFlow](https://stackoverflow.com/questions/64522404/xarray-change-unit-in-time-variable)
- [Ocean-Tools Example](https://github.com/jejjohnson/ocn-tools/blob/main/ocn_tools/_src/geoprocessing/validation.py#L47)
- [nctoolkit hack](https://stackoverflow.com/questions/64624689/xarray-error-when-decoding-netcdf-data-with-time-units-of-years-since)
- [xcdat.decode_time](https://xcdat.readthedocs.io/en/latest/generated/xcdat.decode_time.html)

#### Create DateTime Series

**Dates**

```Python
dates = pd.date_range(start="2000/01/01", freq="D", periods=10, units=D, tz='Asia/Tokyo')
# change timezone
dates = dates.tz_localize("Europe/Berlin")
dates = xr.cftime_range("1990-01", "1992-01", freq="ME")
```

**Times**
```Python
# create time range
times = pd.date_range("11:00", "21:30", freq="30min").time
times = pd.timedelta_range("11:00:00", "21:30:00", freq="30min")
```


#### Create Temporal Features

- [Source - Blog](https://harrisonpim.com/blog/the-best-way-to-encode-dates-times-and-other-cyclical-features)
- [xarray DateTime Features](https://docs.xarray.dev/en/stable/user-guide/time-series.html#datetime-components)

```Python
df['year'] = df['datetime'].dt.year
df['month'] = df['datetime'].dt.month
df['day'] = df['datetime'].dt.day
df['day_of_week'] = df['datetime'].dt.day_of_week
df['day_of_year'] = df['datetime'].dt.day_of_year
df['minute_of_day'] = df['datetime'].dt.hour * 60 + df['datetime'].dt.minute
df['quarter'] = df['datetime'].dt.quarter
df['is_month_end'] = df['datetime'].dt.is_month_end
df['is_leap_year'] = df['datetime'].dt.is_leap_year
date_features = df[[
    'year', 'month', 'day', 'day_of_week', 'day_of_year', 'minute_of_day', 
    'quarter', 'is_month_end', 'is_leap_year'
]].values
```

#### Create Cyclic Temporal Features

[CyclicFeatures](https://feature-engine.trainindata.com/en/latest/user_guide/creation/CyclicalFeatures.html)

```Python

data['hour_sin'] = np.sin(2 * np.pi * data['hour']/24.0)
data['hour_cos'] = np.cos(2 * np.pi * data['hour']/24.0)

def encode(data, col, max_val) :
    data [col + '_sin'] = np.sin(2 * np.pi * data[col]/max_val)
    data [col + '_cos'] = np.cos(2 * np.pi * data[col]/max_val)
    return data

data = encode(data, 'month', 12)
data = encode(data, 'day of week', 7)
```

#### Rescale Time Based on Offset

- [xarray docs](https://docs.xarray.dev/en/stable/user-guide/time-series.html#datetime-components)