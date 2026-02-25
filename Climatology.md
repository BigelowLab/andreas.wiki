Climatology
================

We have a climatology stored for the world region. To date we only store
physical datasets, but we plan to add biogeochemical data.

``` r
suppressPackageStartupMessages({
  library(andreas)
  library(dplyr)
  library(stars)
  library(sf)
  library(ggplot2)
  library(patchwork)
})

path = andreas::copernicus_path("world", "GLOBAL_MULTIYEAR_PHY_001_030")
```

Read the database and filter to one or two variables.

``` r
db = andreas::read_database(path) |>
  dplyr::filter(name %in% c("temp"), 
                depth %in% c("sur", "bot"), 
                period == "month-clim",
                dplyr::between(date, as.Date("2004-01-01"), as.Date("2004-04-30"))) |>
  dplyr::glimpse()
```

    ## Rows: 8
    ## Columns: 8
    ## $ id        <chr> "cmems_mod_glo_phy_my_0.083deg-climatology_P1M-m", "cmems_mo…
    ## $ date      <date> 2004-01-01, 2004-02-01, 2004-03-01, 2004-04-01, 2004-01-01,…
    ## $ time      <chr> "000000", "000000", "000000", "000000", "000000", "000000", …
    ## $ depth     <chr> "bot", "bot", "bot", "bot", "sur", "sur", "sur", "sur"
    ## $ period    <chr> "month-clim", "month-clim", "month-clim", "month-clim", "mon…
    ## $ variable  <chr> "bottomT", "bottomT", "bottomT", "bottomT", "thetao", "theta…
    ## $ treatment <chr> "raw", "raw", "raw", "raw", "raw", "raw", "raw", "raw"
    ## $ name      <chr> "temp", "temp", "temp", "temp", "temp", "temp", "temp", "tem…

Read the rasters.

``` r
x = andreas::read_andreas(db, path)
x
```

    ## stars object with 3 dimensions and 2 attributes
    ## attribute(s), summary of first 1e+05 cells:
    ##               Min.    1st Qu.     Median      Mean    3rd Qu.        Max. NA's
    ## bottomT  -1.786340 -0.7264931 -0.6928006 -0.629441 -0.4987029 -0.08120973 4320
    ## thetao   -1.787805 -1.7665639 -1.7526474 -1.750879 -1.7350688 -1.71163058 4320
    ## dimension(s):
    ##      from   to offset    delta  refsys                    values x/y
    ## x       1 4320   -180  0.08333  WGS 84                      NULL [x]
    ## y       1 2041  90.04 -0.08333  WGS 84                      NULL [y]
    ## time    1    4     NA       NA POSIXct 2004-01-01,...,2004-04-01

``` r
ggplot() +
  geom_stars(data = x['thetao'], downsample = 4) + 
  coord_equal() + 
  facet_wrap(~time)
```

![](Climatology_files/figure-gfm/show-1.png)<!-- -->
