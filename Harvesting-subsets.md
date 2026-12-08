Harvesting subsets
================

Say you want a subset of the CHFC data such as November and December
surface and bottom temps as well as surface and bottom salinity. You
want it for all available years, and you want to walk away with all of
the rasters simply copied to your own directory.

**First preliminaries…**

Be sure that you have [set your data path](https://github.com/BigelowLab/copernicus#configure-data-path), and then run the following..

``` r
suppressPackageStartupMessages({
  library(dplyr)
  library(andreas)
})

dest = make_path("/mnt/s1/projects/ecocast/projects/nrecord/copernicus")
months = c("Nov", "Dec")
vars = c("temp_bot", "temp_sur", "sal_bot", "sal_sur")
REGION = "chfc"
```

# 1 Read a merged databases

Read a merged databases (multiyear and forecast), add a “month”
variable, and filter for the files you want.

``` r
PATH = copernicus_path(REGION)
DB = read_database(PATH, multiple = TRUE) |>
  dplyr::filter(period == "month") |>
  dplyr::mutate(month = format(date, "%b")) |>
  dplyr::filter(month %in% months,
                .name %in% vars)
```

# 2 Build the source filenames

``` r
srcfiles = compose_filename(DB, PATH)
```

# 3 Copy to a destination of your preference

``` r
ok = file.copy(srcfiles, dest, overwrite = TRUE)
```

# Bonus - compress!

``` r
library(compressr)

pack(dest, form = "zip")
```

    ## [1] 0
