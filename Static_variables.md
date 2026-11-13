Static Variables
================

Each regional database, which contains one or more product suites, may
contain a subdirectory of static variables.
[Copernicus](https://data.marine.copernicus.eu/products) usually
provides three standard static variables: bathymetry (`deptho`),
land/water mask (`mask`) and depth levele (`deptho_lev`). We add other
computed static maps computed using the
[terra](https://rspatial.github.io/terra/reference/terrain.html) package
including `slope`, `aspect`, `flowdir`, `roughness`, `TPI` and `TRI`. We
compute a `lut` where each pixel contains the 1-dimensional index
address for the closest “wet” pixel (which might be itself.)

``` r
suppressPackageStartupMessages({
  library(andreas)
  library(dplyr)
  library(stars)
})
path = copernicus_path("chfc", "GLOBAL_ANALYSISFORECAST_PHY_001_024")
list_static(path)
```

    ##  [1] "aspect"     "deptho_lev" "deptho"     "flowdir"    "lut"       
    ##  [6] "mask"       "roughness"  "slope"      "TPI"        "TRI"

Reading them in is easy.

``` r
x = read_static(name = c("deptho", "slope", "aspect"), path)
plot(x["slope"])
```

![](Static_variables_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

``` r
plot(x['aspect'])
```

![](Static_variables_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

#### Remapping points located over land

The `lut` is useful when you are extracting point data from rasters, but
some (or all!) of your points are close to water but not over water. The
location of an animal washed up on a beach is a classic example (or a
sturgeon report from nearshore) - they just miss being located over a
“wet” pixel. It happens. Here’s how you can find the closest available
“wet” pixel given one or more points (some of which are on shore.) The
original locations are shown with open purple circles, and the remapped
locations are shown with closed orange circles.

First read in our example datasets of points which includes Bangor ME
and Manchester NH airports.

``` r
sites = read_buoys()
sites
```

    ## Simple feature collection with 8 features and 3 fields
    ## Geometry type: POINT
    ## Dimension:     XY
    ## Bounding box:  xmin: -71.43556 ymin: 42.3233 xmax: -65.9267 ymax: 44.80722
    ## Geodetic CRS:  WGS 84
    ## # A tibble: 8 × 4
    ##   name  longname                           id                geometry
    ## * <chr> <chr>                              <chr>          <POINT [°]>
    ## 1 wms   Western Maine Shelf                B01    (-70.4277 43.18065)
    ## 2 cms   Central Maine Shelf                E01     (-69.3578 43.7148)
    ## 3 pb    Penobscot Bay                      F01   (-68.99689 44.05495)
    ## 4 ems   Eastern Maine Shelf                I01   (-68.11359 44.10163)
    ## 5 jb    Jordan Basin                       M01   (-67.88029 43.49041)
    ## 6 nec   Northeast Channel                  N01     (-65.9267 42.3233)
    ## 7 bgr   Bangor International Airport       BGR   (-68.82806 44.80722)
    ## 8 mht   Manchester–Boston Regional Airport MHT    (-71.43556 42.9325)

Next we read in the `lut` and remap the points at the airports.

``` r
lut = read_static(name = "lut", path = path)
y = remap_to_water_pixel(sites, lut)

plot(x['deptho'], axes = TRUE, reset = FALSE, 
     extent = sf::st_union(sites) |> sf::st_buffer(dist = 5000), 
     main = "")
points(sites, pch = 1, col = "purple", cex = 1.3)
points(y, pch = 20, col = "orange")
```

![](Static_variables_files/figure-gfm/remap-1.png)<!-- -->

# Getting static variables for a region

Here you have 2 choices… fetch the data from Copernicus or copy-subset
the data from the local `world` database. We maintain the static
variables `deptho`, `mask` and `depth_lev` for every `world` product
suite.

## fetching from Copernicus

Use `andreas::fetch_static()`. This is ok but maybe a little silly if we
already have the global domain data in the `world`.

## copy-crop for local `world`

It is very easy to copy and crop these for a given regional dataset. For
example, use the function `andreas::subset_static_by_region()`. This is
nice because it is quick and you can also get copies of `slope`,
`aspect`, `flowdir`, `roughness`, `TPI` and `TRI`, too, if they are
present.

# Deriving static variables

Beyond `deptho`, `mask` and `depth_lev` there are additional layers we
can derive using the
[terra](https://rspatial.github.io/terra/reference/terrain.html) package
including `slope`, `aspect`, `flowdir`, `roughness`, `TPI` and `TRI`.
See the `andreas::make_static_terrain()` function.

# Accessing the local and `global` static variables

You can always use the simplified `andreas::read_static()` and
`andreas::read_global_static()` to access the static variables without
needing to muck around with databases.
