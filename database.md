The database
================

You may notice a that the database for a given region seems to have
multiple candidates for uniquely identifying rows. First we load things
we’ll need.

``` r
suppressPackageStartupMessages({
  library(andreas)
  library(dplyr)
})

path = copernicus_path("chfc", "GLOBAL_MULTIYEAR_PHY_001_030")
```

Next we read a table that catalogs the records in the database.

``` r
DB = read_database(path) |>
  glimpse()
```

    ## Rows: 88,157
    ## Columns: 9
    ## $ id        <chr> "cmems_mod_glo_phy_my_0.083deg_P1D-m", "cmems_mod_glo_phy_my…
    ## $ date      <date> 1993-01-01, 1993-01-01, 1993-01-01, 1993-01-01, 1993-01-01,…
    ## $ time      <chr> "000000", "000000", "000000", "000000", "000000", "000000", …
    ## $ depth     <chr> "bot", "bot", "mld", "sur", "sur", "sur", "sur", "sur", "sur…
    ## $ period    <chr> "day", "month", "day", "day", "day", "day", "day", "month", …
    ## $ variable  <chr> "bottomT", "bottomT", "mlotst", "so", "thetao", "uo", "vo", …
    ## $ treatment <chr> "raw", "mean", "raw", "raw", "raw", "raw", "raw", "mean", "m…
    ## $ name      <chr> "temp", "temp", "mlotst", "sal", "temp", "uo", "vo", "sal", …
    ## $ .name     <chr> "temp_bot", "temp_bot", "mlotst_mld", "sal_sur", "temp_sur",…

- **id** this is the dataset_id (which I wish I had called it) Keep in
  mind that each product suite has one or more datasets, and each
  dataset will have one or more variables at varying depths and times.

- **date** this is the date to associate with the product, not the
  accession data when added to the database. Perhaps we should have had
  an accession data, but in the meanwhile you should be able to use the
  operating system’s file modification date.

- **time** this is always zero for a period of day or greater, but if we
  ever go sub-daily well use this field to track product time.

- **depth** oddly this is charcater (string) data type. We have some
  variables associated with mioxed layer depth (“mld”), bottom (“bot”),
  surface (“sur”) and sea-surface height (“zos”). We mix these with
  charcater respresentaion of measured depths (in meters). Use the
  `andreas::format_depth()` function to mke sure you are formatting real
  depths consistently.

- **period** this is the representation of what each variable represents
  like an instance (a particular hour) or an interval (day average,
  month average, climatological average *etc*)

- **variable** this is the formal Copernicus short name. We don’t like
  them and so we drag them along but don’t use them. Be cautious as they
  can have compound meaning like “bottomT” refers to both a temperature
  and a depth, that’s OK but it isn’t applied consistently.

- **treatment** this is an indication of how we have treated the data
  internally. If it is as downloaded we call the “raw”, but any other
  thing, like averaging, will result in a value like “mean”

- **name** this is programmable name we use internally - simple, lower
  case, no spaces and refers only to what is measured.

- **.name** this is a consistent compound identifier in the form
  `name_depth`. It is very useful for rapid filtering and
  quicdk-and-dirty displays. But for formal display (tables, reports,
  graphics) it may not be the best choice.

# Thoughts for filtering

## Use `.name` when you can

Using `.name` is the best way to filter by depth and variable, but it
may not be suitable in every situation.

## Add and use `.depth` as needed

If your regional dataset has multiple depths for each variable it may be
difficult to filter based upon a range of depths. In that case you might
consider creating a new column `.depth` that is numeric using the
function
`andreas::add_dot_depth().  Some values in`depth`will be re-mapped from a string to a numeric in`.depth\`
as shown below…

“sur” - \> 0.00 “bot -\> NA”mld” -\> NA “zos” -\> 0
