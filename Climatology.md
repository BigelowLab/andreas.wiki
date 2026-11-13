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
    ## Columns: 9
    ## $ id        <chr> "cmems_mod_glo_phy_my_0.083deg-climatology_P1M-m", "cmems_mo…
    ## $ date      <date> 2004-01-01, 2004-01-01, 2004-02-01, 2004-02-01, 2004-03-01,…
    ## $ time      <chr> "000000", "000000", "000000", "000000", "000000", "000000", …
    ## $ depth     <chr> "bot", "sur", "bot", "sur", "bot", "sur", "bot", "sur"
    ## $ period    <chr> "month-clim", "month-clim", "month-clim", "month-clim", "mon…
    ## $ variable  <chr> "bottomT", "thetao", "bottomT", "thetao", "bottomT", "thetao…
    ## $ treatment <chr> "raw", "raw", "raw", "raw", "raw", "raw", "raw", "raw"
    ## $ name      <chr> "temp", "temp", "temp", "temp", "temp", "temp", "temp", "tem…
    ## $ .name     <chr> "temp_bot", "temp_sur", "temp_bot", "temp_sur", "temp_bot", …

Read the rasters.

``` r
x = andreas::read_andreas(db, path)
x
```

    ## stars object with 3 dimensions and 2 attributes
    ## attribute(s), summary of first 1e+05 cells:
    ##                Min.    1st Qu.     Median      Mean    3rd Qu.        Max. NA's
    ## temp_bot  -1.786340 -0.7264931 -0.6928006 -0.629441 -0.4987029 -0.08120973 4320
    ## temp_sur  -1.787805 -1.7665639 -1.7526474 -1.750879 -1.7350688 -1.71163058 4320
    ## dimension(s):
    ##      from   to offset    delta refsys                    values x/y
    ## x       1 4320   -180  0.08333 WGS 84                      NULL [x]
    ## y       1 2041  90.04 -0.08333 WGS 84                      NULL [y]
    ## time    1    4     NA       NA   Date 2004-01-01,...,2004-04-01

``` r
ggplot() +
  geom_stars(data = x['temp_bot'], downsample = 4) + 
  coord_equal() + 
  facet_wrap(~time)
```

![](Climatology_files/figure-gfm/show-1.png)<!-- -->

## subset-and-copy for regional database

If it is more convenient to have a cropped verion of the climatologies
for your particular regional dataset, then use the
`copy_monthly_climatology.R` Rscript which is called from the
terminal/shell *ala*

    $ Rscript /path/to/copy_monthly_climatology.R --source world-GLOBAL_MULTIYEAR_PHY_001_030.yaml --dst chfc-GLOBAL_MULTIYEAR_PHY_001_030.yaml
