# Admin user guide

There are four admin-oriented sections which can be used to control the system:

1. Admin UI - can be used to edit system data
2. Prefect UI - useful for monitoring the periodic refresh of observation data 
3. Tolgee translations app - used to translate the main user interface
4. `arpav-cline` - Command-line interface used to execute highly privileged operations


## Admin UI

The admin section's main purpose is to allow configuration of properties related to:

- climatic indicators
- spatial regions
- forecast and historical NetCDF datasets
- observation stations and their related measurements

The admin is available at the `<base-url>/admin` path and is protected by an authorization system. Users need 
to provide a suitable `username`/`password` pair in order to gain access to this section.

> [!NOTE]
> ##### Access credentials
> 
> Access credentials to the admin section would have been made available to all relevant parties. If not, please 
> request access

It is divided into the following sections:

1. **Climatic indicators**

2. **Spatial regions**

3. Overviews
    1. **Forecasts**
    2. **Observations**

4. Forecasts
    1. **Coverage configurations**
    2. **Year period groups**
    3. **Models**
    4. **Model groups**
    5. **Time windows**

5. Historical
    1. **Coverage configurations**
    2. **Year period groups**

6. Observations
    1. **Measurements**
    2. **Series configurations**
    3. **Stations**

Each section starts out by showing a _list page_ that allows searching for the relevant elements, which can then be 
inspected and possibly edited in their corresponding _detail page_.


Before looking at each section, let's introduce the concept of a templated string, which is crucial for editing 
resources via the admin UI.

### Templated strings

Many of the UI fields accept a string with special markers, which are to be substituted by concrete values during 
system runtime. These are named **templated strings**.

For example, a forecast coverage configuration may have the following string as its `thredds_url_pattern` property:

```
{forecast_model_base_path}/{climatic_indicator}_avg_{scenario}_{year_period}_ts19762100_ls_{spatial_region}.nc 
```

The special markers are denoted using curly brackets (_e.g_ `{climatic_indicator}`). At runtime, when the system
is considering a context like:

- `climatic_indicator`: `tas-absolute-annual`
- `forecast_model`: `model_ensemble`
- `scenario`: `rcp26`
- `year_period`: `spring`
- `spatial_region`: `arpa_vfvg`

It will be able to take the templated string and turn it into:

```shell
ensymbc/clipped/tas_avg_rcp26_MAM_ts19762100_ls_VFVG.nc 
```

And then use this rendered string in order to find the respective NetCDF file.

Different system entities recognize different markers when substituting templated strings at runtime, as per the 
following table:

<table>
<thead><tr><th>Properties that can be templated</th><th>Valid patterns</th></tr></thead>
<tbody>
<tr><th colspan="2">Overview forecast series</th></tr>
<tr>
    <td>
        <ul>
            <li>netcdf_main_dataset_name</li>
            <li>lower_uncertainty_netcdf_main_dataset_name</li>
            <li>upper_uncertainty_netcdf_main_dataset_name</li>
            <li>thredds_url_pattern</li>
            <li>lower_uncertainty_thredds_url_pattern</li>
            <li>upper_uncertainty_thredds_url_pattern</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>{climatic_indicator} - Name of the scientific variable</li>
            <li>{scenario} - Value of the forecast scenario</li>
        </ul>
    </td>
</tr>
<tr>
<th colspan="2">Overview observation series</th>
</tr>
<tr>
    <td>
        <ul>
            <li>netcdf_main_dataset_name</li>
            <li>thredds_url_pattern</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>{climatic_indicator} - Name of the scientific variable</li>
        </ul>
    </td>
</tr>
<tr>
<th colspan="2">Forecast coverage configuration</th>
</tr>
<tr>
    <td>
        <ul>
            <li>netcdf_main_dataset_name</li>
            <li>lower_uncertainty_main_dataset_name</li>
            <li>upper_uncertainty_main_dataset_name</li>
            <li>thredds_url_pattern</li>
            <li>lower_uncertainty_thredds_url_pattern</li>
            <li>upper_uncertainty_thredds_url_pattern</li>
            <li>wms_main_layer_name</li>
            <li>wms_secondary_layer_name</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>{climatic_indicator} - Name of the scientific variable</li>
            <li>{forecast_model} - Internal value of the current forecast model
            <li>{forecast_model_base_path} - Base path on the THREDDS server where datasets with the current forecast model are to be searched</li>
            <li>{forecast_model_uncertainties_base_path} - Base path on the THREDDS server where datasets with the current forecast model's uncertainty values are to be searched</li>
            <li>{scenario} - Value of the current forecast scenario</li>
            <li>{spatial_region} - Name the current spatial region</li>
            <li>{time_window} - Value of the current forecast time window</li>
            <li>{year_period} - Internal value of the current year period</li>
        </ul>
    </td>
</tr>
<tr>
<th colspan="2">Historical coverage configuration</th>
</tr>
<tr>
    <td>
        <ul>
            <li>netcdf_main_dataset_name</li>
            <li>thredds_url_pattern</li>
            <li>wms_main_layer_name</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>{climatic_indicator} - Name of the scientific variable</li>
            <li>{decade} - Value of the current historical decade</li>
            <li>{spatial_region} - Name the current spatial region</li>
            <li>{reference_period} - Value of the current historical reference period</li>
            <li>{year_period} - Internal value of the current year period</li>
        </ul>
    </td>
</tr>
</tbody>
</table>


### Wildcard strings

In addition to being a templated string, this property is also interpreted as a shell-like pattern. This means that 
it is possible to define a filename pattern which the system will resolve at runtime. Recognized characters:

- `*`: matches everything
- `?`


### Climatic indicators

In the context of the arpav-cline system, a climatic indicator is a grouping of information which is common to a 
combination of:

- A **scientific variable**, like mean temperature, precipitation, etc.
- A **measure type**, like the absolute value of the variable or climatic anomalies
- An **aggregation period**, like annual, thirty year averages, etc.

All other relevant objects in the system, _i.e._ forecast and historical coverages and observations 
measurements are tied to specific climatic indicators. This is thus the place where it is possible to specify 
such aspects as:

- color palette
- data precision
- unit

Additionally, climatic indicators are where some disambiguation configuration parameters are stored, namely:

- The base path for each forecast model's NetCDF files. For example, int the default `tas-absolute-annual` climatic 
  indicator, NetCDF files related to the `ec_earth_racmo22e` model are stored under `EC-EARTH_RACMO22Eymbc/clipped` 
  while files related to the `model_ensemble` model are stored under `ensymbc/clipped`

- The name by which scientific variables are known in third party observation stations APIs. For example, the ARPAV 
  observations API refers to the mean temperature variable as `TDd` while the ARPAFVG observations API refers to it
  as `TAS`


### Spatial regions

Like its name implies, a spatial region is the spatial delimitation of relevant geographical areas in the context of
the system. Together with a climatic indicator, a spatial region is used to define forecast and historical coverages.
A spatial region's most notable property is its `name`.


### Overviews

Overviews are used in the landing page of the frontend in order to provide a succinct status of the region. These are
typically referred to as the _barometro climatico_.

Overview datasets are built to show a temporal series which represents the entire geographical region and therefore do
not have a spatial representation.

##### Forecast overviews

A forecast overview holds relevant information for the system to be able to build a time series of values related to 
forecast data. It is composed of the following properties:

- `climatic_indicator` - The indicator represented in the forecast overview
- `netcdf_main_dataset_name` - Which NetCDF variable holds the relevant data to be gotten by the system. This is a 
  templated string
- `thredds_url_pattern` - The base path for finding the NetCDF file on the THREDDS server. This is a templated string
- `lower_uncertainty_thredds_url_pattern` and `upper_uncertainty_thredds_url_pattern` - Additional base paths for where
  the system can find the respective lower and upper uncertainty NetCDF files. These are templated strings
- `lower_uncertainty_netcdf_main_dataset_name` and `upper_uncertainty_netcdf_main_dataset_name` - Names of the NetCDF 
  variables that have the uncertainty-related data, inside the respective NetCDF files. These are templated strings
- `scenarios` - A list of forecast scenarios for which the system should try to find respective overview coverages


##### Observation overviews

An observation overview holds relevant information for the system to be able to build a time series of values related 
to historical data. It is composed of the following properties:

- `climatic_indicator` - The indicator represented in the historical overview
- `netcdf_main_dataset_name` - Which NetCDF variable holds the relevant data to be gotten by the system. This is a
  templated string
- `thredds_url_pattern` - The base path for finding the NetCDF file on the THREDDS server. This is a templated string


### Forecasts

This section has configurations for forecast-related datasets. The Forecast coverage configurations subsection is where
the actual NetCDF file details are configured. Year period groups, models and time windows are auxiliary configurations.


##### Forecast coverage configurations

A **forecast coverage configuration** is a set of configuration parameters which allow the system to locate and use 
forecast-related NetCDF files served by a THREDDS server. Each forecast coverage configuration represents a number of 
NetCDF files by means of combining its multiple parameters.

A forecast coverage configuration holds information related to a specific set of climatic indicator and spatial region, 
which are usually combined by means of specifying multiple scenarios and both a forecast model group and also a year 
period group. The following are useful properties of forecast coverage configurations:

- scenarios
- year period group
- forecast model group
- time windows
- observation series configurations
- NetCDF-related properties - These provide configuration for the system to be able to find the actual NetCDF files 
  that have data. All of these are templated strings
  - `netcdf_main_dataset_name`, 
  - `thredds_url_pattern`, 
  - `lower_uncertainty_netcdf_main_dataset_name`, 
  - `upper_uncertainty_netcdf_main_dataset_name`, 
  - `lower_uncertainty_thredds_url_pattern`, 
  - `upper_uncertainty_thredds_url_pattern`
- WMS-related properties - `wms_main_layer_name`, `wms_secondary_layer_name`


###### Forecast coverages

At runtime the system is able to take the information contained in the existing forecast coverage configurations and
generate **forecast coverages**. Depending on the respective configuration's `scenarios`, `forecast_model_group`, 
`year_period_group` and `time_windows`, a single forecast coverage configuration can be used to generate multiple 
forecast coverages. While a forecast coverage configuration (FCC) has templated strings and multiple values for its 
properties, a concrete forecast coverage (FC) has only one value for each property and has all its respective 
properties rendered in such a way in order to make it represent a single NetCDF file.

As an example, the FCC denoted by the identifier `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble`
can be used by the system to generate the following forecast coverages:

- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-winter-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-winter-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-spring-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-spring-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-summer-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-summer-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-autumn-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp26-autumn-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-winter-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-winter-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-spring-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-spring-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-summer-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-summer-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-autumn-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp45-autumn-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-winter-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-winter-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-spring-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-spring-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-summer-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-summer-tw2`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-autumn-tw1`
- `forecast-tas-anomaly-thirty_year-arpa_vfvgtaa-all_seasons-ensemble-model_ensemble-rcp85-autumn-tw2`

Each individual FC contains enough information for the system to be able to retrieve the respective data from a NetCDF 
file.




##### Forecast year period groups


##### Forecast models


##### Forecast model groups


##### Forecast time windows


### Historical

##### Historical coverage configurations


##### Historical year period groups


### Observations

##### Observation measurements


##### Observation series configurations


## Prefect UI

## Tolgee translations app

## ARPAV cline CLI
