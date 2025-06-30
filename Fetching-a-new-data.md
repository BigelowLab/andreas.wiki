Fetching a new database
================

# Prerequisites

You will need to install the [copernicus
package](https://github.com/BigelowLab/copernicus) and [nicolaus
package](https://github.com/BigelowLab/nicolaus) before you can fetch
data.

# Fetching Remote Data

You only need this part if you are creating or maintaining a local
archive of data. Here you will walk through look-up-tables (luts), fetch
data, and build a small archve (local database).

## Look up tables

We use look up tables (`lut`), merged with [Copernicus product
description tables](https://github.com/BigelowLab/nicolaus), to allow
users to define a subset of data sets. These `luts` can be configured as
needed, but for out use case we want to know the `dataset_id`,
`variable`, the `depth` and `time` to request. The spatial bounding box
coordinates are not maintained in our default tables, but you could
manage those elsewhere (we do using the [cofbb R
package](https://github.com/BigelowLab/cofbb)). Below is out example we
use for fetching data from the
[GLOBAL_ANALYSISFORECAST_PHY_001_024](https://data.marine.copernicus.eu/product/GLOBAL_ANALYSISFORECAST_PHY_001_024/description)
product suite.

``` r
suppressPackageStartupMessages({
  library(andreas)
  library(copernicus)
  library(dplyr)
  library(stars)
})

lut = read_product_lut(product_id = 'GLOBAL_ANALYSISFORECAST_PHY_001_024') |>
  glimpse()
```

    ## Rows: 20
    ## Columns: 14
    ## $ product_id    <chr> "GLOBAL_ANALYSISFORECAST_PHY_001_024", "GLOBAL_ANALYSISF…
    ## $ dataset_id    <chr> "cmems_mod_glo_phy-cur_anfc_0.083deg_P1D-m", "cmems_mod_…
    ## $ dataset_name  <chr> "daily mean fields from Global Ocean Physics Analysis an…
    ## $ name          <chr> "uo", "vo", "so", "thetao", "wo", "seaSurfaceTemperature…
    ## $ short_name    <chr> "uo", "vo", "so", "thetao", "wo", "sea_surface_temperatu…
    ## $ standard_name <chr> "eastward_sea_water_velocity", "northward_sea_water_velo…
    ## $ units         <chr> "m s-1", "m s-1", "1e-3", "degrees_C", "m s-1", "degrees…
    ## $ depth         <chr> "sur", "sur", "sur", "sur", "sur", "sur", "sur", "mld", …
    ## $ fetch         <chr> "yes", "yes", "yes", "yes", "yes", "no", "no", "yes", "y…
    ## $ mindepth      <dbl> 0, 0, 0, 0, 0, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, N…
    ## $ maxdepth      <dbl> 1, 1, 1, 1, 1, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, N…
    ## $ start_time    <dttm> 2022-06-01, 2022-06-01, 2022-06-01, 2022-06-01, 2022-06…
    ## $ end_time      <dttm> 2025-07-08, 2025-07-08, 2025-07-08, 2025-07-08, 2025-07…
    ## $ n_depth       <dbl> 50, 50, 50, 50, 50, NA, NA, NA, NA, NA, NA, NA, NA, NA, …

Some of the variables are manually curated: `depth`, `fetch`, `mindepth`
and `maxdepth`. The balance are derived from the coperncius catalog
where they are described: `dataset_id`, `dataset_name`, `short_name`,
`standard_name`, `units`, `start_time` and `end_time`. The latter two
tell us the dates between which the products are known to be served.

The manually curated ones are ..

`depth` a descriptive variable with values including ‘sur’, ‘bot’ and
‘mld’, but you could store a numeric depth, too. The only thing to keep
in mind is the numeric depth would be cast to character class.

`fetch` is simple “yes” or “no” - this way you can turn them on and off
as needed to fetch data.

`mindepth` and `maxdepth` are passed to the copernicus package as
min/max filters for searching.

The `name` field is a automatically curated field, we convert
`short_name` to camelCase to purge the underscores (to save annoyance
later when archiving files.)

To be super clear, somebody has to maintain a look up table - it
requires some manual intervention. And you can designed the `LUT` to
serve your own needs. But once the table is set up, it can persist
between R sessions, as we save them in the
`copernicus::copernicus_path("lut")` directory.

## Fetch data

Requests for data from the [Copernicus Marine Data
Store](https://data.marine.copernicus.eu/products) are as simple as
filtering the above LUT for the desired records (rows). We use
`fetch_andreas()` for this, but keep in mind that it is not always
possible to bind attributes (variables in a stars object) if variables
are of varying dimensionality - in particular if they have a depth
dimension when retrieved in native form. To resolve this, the returned
value is a list of stars objects grouped by dataset_id and depth.

``` r
x = lut |>
  dplyr::filter(name %in% c("uo", "vo", "thetao", "mlotst")) |>
  fetch_andreas(time = Sys.Date() + c(0,1), 
                bb = cofbb::get_bb("gom"))
x
```

    ## [[1]]
    ## stars object with 3 dimensions and 2 attributes
    ## attribute(s):
    ##                Min.     1st Qu.       Median        Mean    3rd Qu.      Max.
    ## uo [m/s] -0.5363692 -0.05019128  0.007001869  0.01564951 0.06856937 1.0089064
    ## vo [m/s] -0.4860465 -0.06886952 -0.022238390 -0.01759527 0.02350782 0.5347012
    ##          NA's
    ## uo [m/s] 5360
    ## vo [m/s] 5360
    ## dimension(s):
    ##      from  to         offset    delta  refsys x/y
    ## x       1 109         -72.04  0.08333      NA [x]
    ## y       1  85          46.04 -0.08333      NA [y]
    ## time    1   2 2025-06-30 UTC   1 days POSIXct    
    ## 
    ## [[2]]
    ## stars object with 3 dimensions and 1 attribute
    ## attribute(s):
    ##                Min.  1st Qu.   Median     Mean 3rd Qu.     Max. NA's
    ## thetao [°C] 10.5592 15.51624 17.78353 18.49317 21.7085 28.21429 5360
    ## dimension(s):
    ##      from  to         offset    delta  refsys x/y
    ## x       1 109         -72.04  0.08333      NA [x]
    ## y       1  85          46.04 -0.08333      NA [y]
    ## time    1   2 2025-06-30 UTC   1 days POSIXct    
    ## 
    ## [[3]]
    ## stars object with 3 dimensions and 1 attribute
    ## attribute(s):
    ##                Min.  1st Qu.   Median     Mean  3rd Qu.     Max. NA's
    ## mlotst [m] 6.682765 10.46302 10.46302 10.74294 10.57101 19.41123 5360
    ## dimension(s):
    ##      from  to         offset    delta  refsys x/y
    ## x       1 109         -72.04  0.08333      NA [x]
    ## y       1  85          46.04 -0.08333      NA [y]
    ## time    1   2 2025-06-30 UTC   1 days POSIXct

## Archiving data

You can download and archive data using the database functionality
provided in this package. There are a number of ways to manage suites of
data, this is just one fairly light weight method.

Here, we store data in a directory tree that starts with `region` and
`product` at it’s root. Within the `product` we divide by `year`,
`monthday`. Within in each `monthday` directory there are one or more
files uniquely named to provide complete identification of datasetid,
time, depth, period, variable and treatment. Each file contains one
raster for one variable at one depth and one time.

Here is an example of a file name that follows this pattern
`datasetid__date_time_depth_period_variable_treatment.tif`.

    nwa/GLOBAL_ANALYSISFORECAST_PHY_001_024/2022/0601/cmems_mod_glo_phy-cur_anfc_0.083deg_P1D-m__2022-06-01T000000_sur_day_uo_raw.tif

Here you can see that data set id and the rest of the identifiers are
separated by a double underscore to aid in programmatic parsing. Time
includes the hour in case we ever want to download the 6-hour data sets.
Depth is currently only expressed as “sur”, “bot” and “mld”, but use of
measured values such as “1.493” *etc.* is allowed but not currently
used. The treatment, `raw`, in this case means the values are as
downloaded, however, if you ever wanted to roll your own running mean
(say 8-day rolling mean) or some other statistic this naming system
provides the flexibility you will need.

**NOTE** Don’t forget to [set your root data
path](https://github.com/BigelowLab/copernicus?tab=readme-ov-file#configure-data-path.).

First we define an output path for the Gulf of Maine data. The path
isn’t created until data is written to it. Then we simply call fetch and
write individual GeoTIFF files into a database structure. Note that we
provide an identifier that provides the provenance of the data - that’s
what the `attrs` is all about. We receive, in turn, a table that serves
as a database.

    path = copernicus::copernicus_path("gom", "GLOBAL_ANALYSISFORECAST_PHY_001_024")
    x = x[[1]]
    attrs = attr(x, "andreas")
    dataset_id = attrs$dataset_id
    dates = attrs$time

Now we step through each variable in the stars object.

    db = lapply(names(x),
      function(nm){
        db = sprintf("%s__%s_%s_%s_%s_%s%s",
                     dataset_id,
                     format(dates, "%Y-%m-%dT000000"),
                     "sur", 
                     "day",
                     nm,
                     "raw",
                     ".tif") |>
          decompose_filename()
        for(i in seq_along(dates)) write_copernicus(dplyr::slice(x[nm], "time", i), 
                                                    dplyr::slice(db, i),
                                                    path)
        db
      }) |>
      dplyr::bind_rows()

Since this is the first time you have downloaded and archived data, be
sure to save the database.

    write_database(db, path)
