---
title: "Mapping rock thickness through time with Macrostrat columns"
summary: "Use two Macrostrat API calls in R, one for the thickness of sedimentary units and one for the column outlines, then bind them by column ID to map the Precambrian, Paleozoic, Mesozoic and Cenozoic."
date: 2026-12-06
draft: false
authors:
  - me
tags:
  - R
  - Figures
  - Tutorial
  - Teaching
  - Macrostrat
output:
  md_document:
    variant: gfm
    preserve_yaml: true
---

The [Macrostrat database](https://macrostrat.org/) organizes the rock
record into *columns*. Each column is a stack of rock units for one
area, and each unit has an age range and a thickness. This means we can
map how much sedimentary rock accumulated in each column during each era
of Earth history.

The thickness data and the column outlines come from two different parts
of the [API](https://macrostrat.org/api/v2). The `/units` route returns
the age and thickness of each unit but no outlines. The `/columns` route
returns the outline of each column but no rock data. In this post we
call each one, calculate thickness by era from the units, and then join
the result to the outlines using the column ID (`col_id`). This builds
on my earlier post on [making a geological map with Macrostrat and
ggplot](/blog/making-a-geological-map-with-macrostrat-and-ggplot/).

## Load the packages

First we load the packages. We use `sf` for the spatial data, `ggplot2`
for the maps, and a few `tidyverse` packages to organize the data. The
basemap uses data from [Natural
Earth](https://www.naturalearthdata.com/).

``` r
library(ggplot2)
library(sf)
library(dplyr)
library(tidyr)
library(readr)
library(ggspatial)
library(rnaturalearth)
library(rnaturalearthdata)
```

## Call 1: the column outlines

The `/columns` route returns one polygon for each column. Using
`format=geojson_bare` returns GeoJSON that `read_sf()` can read
directly. The `projects` variable selects Macrostrat projects, which
cover broad regions. I use projects 1 and 7, but you can change these
IDs. These projects generally cover the main Macrostrat project data.

The download is saved to a local file the first time the code runs.
After that the code reads the saved copy so we are not calling the API
every time we knit.

``` r
dir.create("data", showWarnings = FALSE)

projects <- "1,7"
columns_file <- "data/columns.geojson"

if (!file.exists(columns_file)) {
  columns_url <- paste0(
    "https://macrostrat.org/api/v2/columns?project_id=", projects,
    "&format=geojson_bare"
  )
  raw_columns <- read_sf(columns_url)

  # The API also returns nested properties (for example a list of reference
  # IDs in `refs`) that GeoJSON files written by sf cannot store. We only need
  # the ID and the name, so keep those before saving.
  raw_columns <- raw_columns |> select(any_of(c("col_id", "col_name")))
  if (!"col_name" %in% names(raw_columns)) {
    raw_columns$col_name <- paste("Column", raw_columns$col_id)
  }

  st_write(raw_columns, columns_file, quiet = TRUE)
}

columns <- read_sf(columns_file) |>
  mutate(col_id = as.integer(col_id))

# each column should appear exactly once
stopifnot(!anyDuplicated(columns$col_id))
```

This returns 1013 columns. We only use the ID (`col_id`), the name, and
the outline from this call.

## Call 2: the units

Next we get every unit in the same projects from the `/units` route.
Adding `response=long` returns the fields we need: the top and bottom
ages in millions of years (`t_age`, `b_age`), the thickness, the rock
types in the unit, and the units directly above and below it. Macrostrat
stores both a maximum (`max_thick`) and a minimum (`min_thick`)
thickness for each unit. I use the maximum here. To use the minimum,
change `thickness_field`. Some of the Precambrian rocks may not have a minimum thickness.

We do not filter for sedimentary rock in the URL. A Macrostrat lithology
filter keeps a unit if *any* of its rocks match, so a unit that is half
basalt would still be returned. The filter also removes neighboring
units that we need later to work out how units are stacked. Instead, we
download all units and sort them in R.

``` r
thickness_field <- "max_thick"
units_file <- "data/units.csv"

if (!file.exists(units_file)) {
  options(timeout = 600)
  units_url <- paste0(
    "https://macrostrat.org/api/v2/units?project_id=", projects,
    "&response=long&format=csv"
  )
  download.file(units_url, units_file, mode = "wb", quiet = TRUE)
}

units_raw <- read_csv(units_file, show_col_types = FALSE) |>
  distinct(unit_id, .keep_all = TRUE)
```

## Keep only the sedimentary part of each unit

Many units contain more than one rock type. The `lith` field lists each
rock type with a proportion, for example
`shale siliciclastic sedimentary ~ 0.83 | tuff volcanic igneous ~ 0.17`.
We count sedimentary rocks and *metasedimentary* rocks (sedimentary
rocks that have been metamorphosed, such as quartzite, slate, and
marble). Including metasedimentary rock is important for the
Precambrian, where many sedimentary rocks have been altered.
Volcanic and plutonic rocks are not counted.

The thickness of each unit is multiplied by the fraction of its rock
types that count. A unit that is sedimentary but contains 17% tuff contributes 83% of its
thickness. The proportions are rescaled to add to 1.

``` r
sed_share <- function(lith) {
  vapply(strsplit(lith, "|", fixed = TRUE), function(parts) {
    parts <- trimws(parts)
    prop  <- suppressWarnings(as.numeric(sub(".*~ *", "", parts)))
    words <- strsplit(trimws(sub("~.*$", "", parts)), " +")
    class <- vapply(words, function(w) w[length(w)], "")            # last word
    type  <- vapply(words, function(w) if (length(w) > 1) w[length(w) - 1] else "", "")
    keep  <- class == "sedimentary" | type == "metasedimentary"
    if (all(is.na(prop)) || sum(prop, na.rm = TRUE) == 0) return(0)
    sum(prop[keep], na.rm = TRUE) / sum(prop, na.rm = TRUE)
  }, numeric(1))
}

units_all <- units_raw |>
  mutate(
    share  = sed_share(coalesce(lith, "")),
    thick  = .data[[thickness_field]],
    usable = coalesce(!is.na(t_age) & !is.na(b_age) & !is.na(thick) &
                        thick > 0 & t_age >= 0 & b_age > t_age, FALSE)
  )
```

Some units have a very large maximum thickness and no sedimentary units
recorded above or below them in their column. For example, the Neruokpuk
Formation is listed at 13,400 m in four columns in the Yukon and
Mackenzie area, and the Red Clastics at 12,000 m in four columns in
Iowa. These values look like the maximum for a whole basin copied into
each column, so I leave out lone units thicker than 10,000 m. You can
change this limit with `lone_limit`.

``` r
lone_limit <- 10000

# IDs of units that contain some sedimentary or metasedimentary rock
sed_ids <- units_all$unit_id[units_all$share > 0]

# TRUE if any unit in a list like "8959,8960" is one of those
links_sed <- function(x) {
  vapply(strsplit(coalesce(as.character(x), ""), ",", fixed = TRUE),
         function(v) any(suppressWarnings(as.integer(v)) %in% sed_ids),
         logical(1))
}

units_all <- units_all |>
  mutate(
    lone_giant = !links_sed(units_above) & !links_sed(units_below) &
      coalesce(thick, 0) > lone_limit,
    usable = usable & !lone_giant,
    sed_thick = if_else(usable, thick * share, 0)
  )

units_all |>
  filter(lone_giant) |>
  select(col_id, unit_name, t_age, b_age, max_thick)
```

    ## # A tibble: 12 × 5
    ##    col_id unit_name                t_age b_age max_thick
    ##     <dbl> <chr>                    <dbl> <dbl>     <dbl>
    ##  1    322 Kuskokwim Gp              89.8  110.     12000
    ##  2   1473 Neruokpuk Fm             591.   643.     13400
    ##  3   1474 Neruokpuk                591.   643.     13400
    ##  4   1646 Neruokpuk Fm             591.   643.     13400
    ##  5   1647 Neruokpuk Fm             656.   720      13400
    ##  6    799 Seal Lake                902.   951.     10400
    ##  7     80 Red Clastics            1000   1140      12000
    ##  8     89 Red Clastics            1040   1060      12000
    ##  9     81 Red Clastics            1040   1120      12000
    ## 10     88 Red Clastics            1060   1080      12000
    ## 11     81 Chengwatana Volcanic Gp 1130   1160      15000
    ## 12     80 Chengwatana Volcanic Gp 1144   1210      15000

Of the 24,939 units, 19,169 have usable ages and thickness and at least
some sedimentary or metasedimentary rock. 1,010 of them are mixtures, so
only part of their thickness counts. Each unit has the `col_id` of its
column, which is what we use to connect it to an outline.

## Slice the thickness by era

Some units span the boundary between two eras. For example, a 400 m
limestone that ran from 300 to 200 million years ago spans the Paleozoic
and the Mesozoic. We split its thickness between the two eras based on
how much of its age range falls in each. The Mesozoic starts at about
251.9 Ma, so 48.1 of the 100 million years (48%) are Paleozoic and 52%
are Mesozoic, which puts about 192 m in the Paleozoic and 208 m in the
Mesozoic.

This assumes the rock accumulated at a constant rate. That is rarely
true, but it is a reasonable first approximation.

``` r
eras <- tibble(
  era    = c("Precambrian", "Paleozoic", "Mesozoic", "Cenozoic"),
  top    = c(538.8, 251.902, 66, 0),      # younger boundary, Ma
  bottom = c(Inf,   538.8,   251.902, 66), # older boundary, Ma
  label  = c("Precambrian (older than 538.8 Ma)",
             "Paleozoic (538.8 to 251.9 Ma)",
             "Mesozoic (251.9 to 66 Ma)",
             "Cenozoic (66 Ma to today)")
) |>
  mutate(era = factor(era, levels = era),
         label = factor(label, levels = label))

era_names <- as.character(eras$era)

units_era <- units_all
for (i in seq_len(nrow(eras))) {
  overlap <- pmax(0, pmin(units_era$b_age, eras$bottom[i]) -
                     pmax(units_era$t_age, eras$top[i]))
  units_era[[era_names[i]]] <-
    if_else(units_era$usable,
            units_era$sed_thick * overlap / (units_era$b_age - units_era$t_age), 0)
}
```

We check that the era thicknesses add back up to the total sedimentary
thickness.

``` r
stopifnot(isTRUE(all.equal(sum(as.matrix(units_era[, era_names])),
                           sum(units_era$sed_thick))))
```

## Do not count the same rock twice

Adding up every unit in a column overestimates thickness. Some units in
Macrostrat occupy the *same* position in the stack, such as a formation
and its members, or lateral equivalents. The Ridge Basin column in
California is an example. Three units (Violin Breccia, Peace Valley
Formation and Ridge Route Formation) all formed between 4.9 and 8.3
million years ago, 8,000 to 10,000 m each. Adding them gives about
26,000 m of rock for an interval that is represented by only one of them
at any place.

Each unit in the database lists the units directly above and below it.
We use this to find every path from the top to the bottom of each
section, and we use the thickest path as the thickness of the section.
Units that are side by side fall on different paths, so only one of them
is counted.

``` r
parse_ids <- function(x) {
  v <- suppressWarnings(as.integer(strsplit(x, ",", fixed = TRUE)[[1]]))
  v[!is.na(v) & v > 0]
}

row_of <- setNames(seq_len(nrow(units_era)), units_era$unit_id)

# for each unit, the rows of the units directly below it
below <- lapply(seq_len(nrow(units_era)), function(i) {
  v <- unname(row_of[as.character(parse_ids(units_era$units_below[i]))])
  v <- v[!is.na(v) & v != i]
  # a unit below must not be younger than the one above it
  v[is.na(units_era$t_age[v]) | is.na(units_era$t_age[i]) |
      units_era$t_age[v] >= units_era$t_age[i] - 1e-6]
})

# the database sometimes says A is below B and B is below A (interfingering);
# those pairs have no clear order, so we drop them
below <- lapply(seq_along(below), function(i) {
  below[[i]][!vapply(below[[i]], function(j) i %in% below[[j]], logical(1))]
})

# work from the bottom of every stack upward
above <- vector("list", nrow(units_era))
for (i in seq_along(below)) for (j in below[[i]]) above[[j]] <- c(above[[j]], i)
remaining <- lengths(below)
queue <- which(remaining == 0)
bottom_up <- integer(0)
while (length(queue)) {
  u <- queue[1]; queue <- queue[-1]
  bottom_up <- c(bottom_up, u)
  for (a in above[[u]]) {
    remaining[a] <- remaining[a] - 1
    if (remaining[a] == 0) queue <- c(queue, a)
  }
}
stopifnot(length(bottom_up) == nrow(units_era))   # every unit has a place in a stack

# thickest path from each unit down to the bottom of its stack, for each era
unit_weights <- as.matrix(units_era[, era_names])
stack_best   <- unit_weights
for (u in bottom_up) {
  if (length(below[[u]])) {
    stack_best[u, ] <- unit_weights[u, ] +
      apply(stack_best[below[[u]], , drop = FALSE], 2, max)
  }
}
```

Then we take the thickest path in each section and add the sections
together for each column. Sections in a column usually cover different
time intervals, so they can be added.

``` r
section_thickness <- units_era |>
  select(col_id, section_id) |>
  bind_cols(as_tibble(stack_best)) |>
  group_by(col_id, section_id) |>
  summarise(across(all_of(era_names), max), .groups = "drop")

column_totals <- section_thickness |>
  group_by(col_id) |>
  summarise(across(all_of(era_names), sum), .groups = "drop")

# the same sums with no stacking logic, only to show what it changes
column_naive <- units_era |>
  group_by(col_id) |>
  summarise(across(all_of(era_names), sum), .groups = "drop")

# a column-era can only get thinner when we stop double counting
stopifnot(all(column_totals[era_names] <=
                column_naive[match(column_totals$col_id, column_naive$col_id),
                             era_names] + 1e-6))

# sanity limit: no column should hold 30 km of sediment from a single era
stopifnot(max(unlist(column_totals[era_names])) < 30000)

era_thickness <- column_totals |>
  pivot_longer(all_of(era_names), names_to = "era", values_to = "thickness") |>
  filter(thickness > 0)
```

Avoiding double counting removes 6.4% of the thickness. The thickest
single column-era is 25,869 m, and 3 columns hold more than 30,000 m
when all four eras are added together. These are long records rather
than double counts and may not directly represent what you'd find if you drilled there.

We now have a table with one row per column and a thickness for each
era.

``` r
# an era with no sedimentary rock in a column is "no record", not zero
column_thickness <- column_totals |>
  mutate(across(all_of(era_names), ~ na_if(.x, 0)))

head(column_thickness)
```

    ## # A tibble: 6 × 5
    ##   col_id Precambrian Paleozoic Mesozoic Cenozoic
    ##    <dbl>       <dbl>     <dbl>    <dbl>    <dbl>
    ## 1      2          NA     2421.       NA       NA
    ## 2      3          NA     2766.       NA       NA
    ## 3      4          NA     2874.       NA       NA
    ## 4      5          NA     2534.       NA       NA
    ## 5      6          NA     2650.       NA       NA
    ## 6      7          NA     4370        NA       NA

## Bind the thickness to the outlines

Now we join the thickness table to the column outlines using `col_id`.
We keep every outline. Columns with no sedimentary units get missing
values.

``` r
column_map <- columns |>
  select(col_id, col_name) |>
  left_join(column_thickness, by = "col_id")
```

Before making the map, we check that the two calls agree.

``` r
# units with some sedimentary rock whose column has no outline in the columns call
n_orphan_units <- sum(units_era$sed_thick > 0 & !units_era$col_id %in% columns$col_id)

# columns with an outline but no sedimentary rock in any era
n_empty_columns <- sum(!columns$col_id %in% era_thickness$col_id)

# the join must keep one row per column, and must not lose thickness
stopifnot(nrow(column_map) == nrow(columns))

kept <- era_thickness |> filter(col_id %in% columns$col_id)
joined_total <- column_map |>
  st_drop_geometry() |>
  select(all_of(era_names)) |>
  unlist() |>
  sum(na.rm = TRUE)
stopifnot(isTRUE(all.equal(joined_total, sum(kept$thickness))))
```

Here 0 units belong to a column that the columns call did not return,
and 66 columns have an outline but no sedimentary rock. Orphan units
usually mean the two calls used different filters, such as different
`projects`. Empty columns are gray on the map.

## Make the four-panel map

To make one panel per era with `facet_wrap()`, we need one row for each
column and era. Thickness varies by orders of magnitude, so we group it
into bins. Columns with no sedimentary rock for an era are gray (“No
record”). No record is not the same as zero thickness. The rock may
never have been deposited, may have been eroded, or may not be in the
database.

``` r
bin_breaks <- c(0, 100, 500, 1000, 2500, 5000, 10000, 20000, Inf)
bin_labels <- c("< 100", "100-500", "500-1,000", "1,000-2,500",
                "2,500-5,000", "5,000-10,000", "10,000-20,000", "> 20,000")

column_long <- column_map |>
  pivot_longer(cols = all_of(as.character(eras$era)),
               names_to = "era", values_to = "thickness") |>
  mutate(
    label = factor(era, levels = as.character(eras$era),
                   labels = levels(eras$label)),
    thick_bin = as.character(cut(thickness, breaks = bin_breaks,
                                 labels = bin_labels, right = FALSE)),
    thick_bin = replace_na(thick_bin, "No record"),
    thick_bin = factor(thick_bin, levels = c(bin_labels, "No record"))
  )

stopifnot(nrow(column_long) == 4 * nrow(columns))
```

We use a Lambert azimuthal equal-area projection so that columns at high
latitude are not stretched. `coord_sf()` projects the outlines, and the
map extent is set in projected meters with `map_xlim` and `map_ylim`.

``` r
laea <- "+proj=laea +lat_0=35 +lon_0=-100 +datum=WGS84"
map_xlim <- c(-4500000, 4500000)
map_ylim <- c(-3100000, 5900000)

world <- ne_countries(scale = "medium", returnclass = "sf")

thick_colors <- c(
  viridisLite::viridis(8, option = "mako", direction = -1,
                       begin = 0.1, end = 0.9),
  "grey90"
)

thickness_map <- ggplot() +
  geom_sf(data = world, fill = "grey97", color = "grey70",
          linewidth = 0.15) +
  geom_sf(data = column_long, aes(fill = thick_bin),
          color = "white", linewidth = 0.03) +
  facet_wrap(~ label, ncol = 2) +
  scale_fill_manual(values = thick_colors, drop = FALSE,
                    name = "Sedimentary and metasedimentary thickness (m)") +
  coord_sf(crs = laea, xlim = map_xlim, ylim = map_ylim, expand = FALSE) +
  annotation_scale(location = "bl", width_hint = 0.25) +
  guides(fill = guide_legend(nrow = 2, title.position = "top")) +
  theme_bw(base_size = 10) +
  theme(
    panel.background = element_rect(fill = "aliceblue"),
    panel.grid.major = element_line(color = "grey85", linewidth = 0.2,
                                    linetype = "dashed"),
    axis.text = element_blank(),
    axis.ticks = element_blank(),
    strip.background = element_blank(),
    strip.text = element_text(face = "bold", hjust = 0),
    legend.position = "bottom"
  )

thickness_map
```

![](index_files/figure-gfm/map-1.png)<!-- -->

Note that the `theme()` settings come after `theme_bw()`. A complete
theme like `theme_bw()` overwrites any settings that come before it.

## What does each era look like?

This table summarizes each era: how many columns have a record, and the
median and maximum thickness.

``` r
era_summary <- column_long |>
  st_drop_geometry() |>
  filter(!is.na(thickness)) |>
  group_by(era) |>
  summarise(columns = n(),
            median_m = median(thickness),
            max_m = max(thickness))

eras |>
  select(era) |>
  mutate(era = as.character(era)) |>
  left_join(era_summary, by = "era") |>
  knitr::kable(digits = 0, format.args = list(big.mark = ","),
               col.names = c("Era", "Columns with record",
                             "Median thickness (m)", "Maximum thickness (m)"))
```

| Era         | Columns with record | Median thickness (m) | Maximum thickness (m) |
|:------------|--------------------:|---------------------:|----------------------:|
| Precambrian |                 291 |                1,524 |                25,869 |
| Paleozoic   |                 659 |                2,532 |                24,549 |
| Mesozoic    |                 495 |                1,660 |                20,644 |
| Cenozoic    |                 505 |                  630 |                15,617 |

This table lists the thickest column in each era.

``` r
column_long |>
  st_drop_geometry() |>
  filter(!is.na(thickness)) |>
  group_by(era) |>
  slice_max(thickness, n = 1, with_ties = FALSE) |>
  ungroup() |>
  select(era, col_name, thickness) |>
  knitr::kable(digits = 0, format.args = list(big.mark = ","),
               col.names = c("Era", "Column", "Thickness (m)"))
```

| Era         | Column                                  | Thickness (m) |
|:------------|:----------------------------------------|--------------:|
| Cenozoic    | Ridge Basin                             |        15,617 |
| Mesozoic    | Mount Diablo North Fork                 |        20,644 |
| Paleozoic   | Winnemucca-battle Mountain Area, Nevada |        24,549 |
| Precambrian | East Glacier Lake Nahanni               |        25,869 |

Our four panels tell us a story of changing loci of deposition through time and the record of both tectonics and sea level change across North America. For example, we see a major shift in sedimentation towards the Gulf coast during the Mesozoic and Cenozoic. This is happening as the Gulf opens and sea level falls from Mesozoic highs.

## Some cautions

- **Maximum thickness** is the upper end of what the database records
  for a unit, so the totals lean thick. Try `min_thick` and see how the
  map changes.
- **Even spreading** of a unit’s thickness across its age range is an
  assumption, as described above.
- **Columns are composites.** A column summarizes the geology of an area
  and may blend several local sections, so it is a regional picture, not
  a drill hole.
- **Sedimentary** here means the sedimentary and metasedimentary share
  of each unit, using the rock proportions the database lists. Volcanic
  and plutonic rock is left out, and a unit with no rock type recorded
  counts as zero.
- **Lone units thicker than 10,000 m** are left out, as described above.
  A real thick unit with no sedimentary neighbors recorded would also be
  dropped.
- **Double counting** is handled by taking the thickest stack of units
  in each section. Separate sections of one column that cover the same
  span of time are still added together. That affects very little rock
  (under about 1% of the total), but it is not zero.
- **Gray is not zero.** It means no sedimentary rock is recorded for
  that era in the database.

## Try it yourself

You can change the map with a few edits:

- Change which rock counts by editing `sed_share()` (for example, count
  only carbonates), or add `&environ_class=marine` to the units URL to
  keep only marine units. The IDs and names are listed on the
  [lithologies definitions
  page](https://macrostrat.org/api/defs/lithologies).
- Change `projects` to cover a different region. Use the same value in
  both calls so the units and outlines match.
- Replace the four eras with periods by editing the `eras` table.
- Zoom the map by editing `map_xlim` and `map_ylim`.

The [columns](https://macrostrat.org/api/columns) and
[units](https://macrostrat.org/api/v2/units) pages document every filter
you can use. If you make a map with this code, I would like to see it.
