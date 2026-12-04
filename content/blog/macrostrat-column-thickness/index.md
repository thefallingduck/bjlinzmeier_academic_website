---
title: "Mapping rock thickness through time with Macrostrat columns"
summary: "Use two Macrostrat API calls in R, one for the thickness of sedimentary units and one for the column outlines, then bind them by column ID to map the Precambrian, Paleozoic, Mesozoic and Cenozoic."
date: 2026-11-04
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

A [Macrostrat](https://macrostrat.org/) *column* is a stack of rock
units that represents the geology beneath one place on the map. Each
unit in the stack has a thickness and an age range, which means we can
ask a simple question of every column at once: **how much sedimentary
rock was laid down there during each era?**

The trick is that Macrostrat keeps the numbers and the map shapes in
different places. The `/units` route knows how thick each unit is and
when it formed, but it does not return outlines. The `/columns` route
returns the outline of every column, but not the rock inside it. In this
post we make one call to each, do the thickness arithmetic on the units,
and then bind the result to the column outlines using the column ID that
both calls share. If you read my earlier post on [making a geological
map with Macrostrat and
ggplot](/blog/making-a-geological-map-with-macrostrat-and-ggplot/), this
one uses the same tools but swaps a single formation for every column in
the database.

## Load the packages

We use `sf` for the spatial data and `ggplot2` for the maps. The basemap
comes from [Natural Earth](https://www.naturalearthdata.com/).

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

The `/columns` route returns one polygon per column. Asking for
`format=geojson_bare` hands back plain GeoJSON that `read_sf()` can read
directly. Here `projects` selects Macrostrat projects, which are broad
geographic regions; I use projects 1 and 7, but you can add or remove
IDs.

Downloading the same data every time you knit is slow and unkind to the
server, so we save a local copy the first time and reuse it afterwards.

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

That gives us 1013 columns. Each has an ID (`col_id`), a name, and an
outline. The outlines are all we take from this call.

## Call 2: the units

Now we ask the `/units` route for every unit in the same projects. The
`response=long` option adds the fields we need: the top and bottom ages
in millions of years (`t_age`, `b_age`), the thickness in meters, the
list of rock types in the unit, and which units sit directly above and
below it. Thickness can vary across a column’s area, so the database
stores a maximum (`max_thick`) and a minimum (`min_thick`). I use the
maximum here, and you can switch to the minimum by changing
`thickness_field`.

Notice that the URL does not ask for sedimentary rock. A Macrostrat
filter keeps a unit if *any* of its rocks match, so a “sedimentary”
filter still returns a unit that is half volcanic, and it would hide the
neighboring units we need to understand how the rock is stacked. So we
download everything and do the sorting ourselves.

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

Many units are a mixture. The `lith` field lists each rock type with a
proportion, for example
`shale siliciclastic sedimentary ~ 0.83 | tuff volcanic igneous ~ 0.17`.
We count a rock type if it is sedimentary, or if it is
*metasedimentary*: a sedimentary rock that has been squeezed and heated,
such as quartzite, slate or marble. That matters for old rocks. Many
Precambrian sediments have been metamorphosed, so counting only
unaltered sedimentary rock would erase them from the map. Volcanic and
plutonic rock does not count.

Each unit’s thickness is multiplied by the share of its rock types that
qualify, so a unit that is 17% tuff contributes 83% of its thickness. I
scale the proportions so they add up to 1, which assumes the rock types
that were not listed look like the ones that were.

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
                        thick > 0 & t_age >= 0 & b_age > t_age, FALSE),
    sed_thick = if_else(usable, thick * share, 0)
  )
```

Of the 24,939 units, 19,179 have usable ages and thickness and at least
some sedimentary or metasedimentary rock. 1,011 of them are mixtures, so
only part of their thickness counts. Each one carries the `col_id` of
the column it belongs to, and that ID is the only thing that connects it
to an outline.

## Slice the thickness by era

Here is the one idea worth slowing down for. A unit does not always sit
neatly inside one era. A 400 m limestone that ran from 300 to 200
million years ago spans the Paleozoic and the Mesozoic. We share its
thickness between the two eras in proportion to how much of its time
span falls in each: the Mesozoic starts at about 251.9 Ma, so 48.1 of
the 100 million years (48%) are Paleozoic and 52% are Mesozoic, which
puts about 192 m in the Paleozoic and 208 m in the Mesozoic.

This assumes the rock accumulated at a steady rate, which is rarely
exactly true, but it is a fair first approximation and it keeps every
meter of rock accounted for.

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

A quick check that we did not create or lose any rock: the era pieces
should add back up to the sedimentary thickness we started with.

``` r
stopifnot(isTRUE(all.equal(sum(as.matrix(units_era[, era_names])),
                           sum(units_era$sed_thick))))
```

## Do not count the same rock twice

Adding up every unit in a column sounds right, but it overcounts.
Macrostrat sometimes lists units that occupy the *same* place in the
stack: a formation and the members inside it, or neighbors that are the
same layer of rock in different places (lateral equivalents). The Ridge
Basin column in California is a good example. Three units (Violin
Breccia, Peace Valley Formation and Ridge Route Formation) all formed
between 4.9 and 8.3 million years ago, 8,000 to 10,000 m each, side by
side. Adding them gives about 26,000 m of rock for a stretch of time
that only has room for one of them.

The database does record how units are stacked: each unit lists the
units directly above and below it. That lets us treat each section of a
column as a set of possible paths from top to bottom. The thickness of
the section is the thickest path, not the sum of everything. Units that
sit side by side are alternatives on different paths, and only the
thickest one is counted.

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

Now we take the thickest path in each section, and add up the sections
in each column. Sections of one column are separate chunks of the
record, usually from different time intervals, so they can be added.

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

Avoiding double counting removes 6.3% of the thickness. The thickest
single column-era is 25,869 m, and 3 columns hold more than 30,000 m
when all four eras are added together. Those are long records (for
example, several thick Neoproterozoic formations stacked one above the
other), not double counts.

At this point we have a plain table with no geography in it: one row per
column, with a thickness for each era, which is the shape we need for
the join.

``` r
# an era with no sedimentary rock in a column is "no record", not zero
column_thickness <- column_totals |>
  mutate(across(all_of(era_names), ~ na_if(.x, 0)))

head(column_thickness)
```

    ## # A tibble: 6 x 5
    ##   col_id Precambrian Paleozoic Mesozoic Cenozoic
    ##    <dbl>       <dbl>     <dbl>    <dbl>    <dbl>
    ## 1      2          NA     2421.       NA       NA
    ## 2      3          NA     2766.       NA       NA
    ## 3      4          NA     2874.       NA       NA
    ## 4      5          NA     2534.       NA       NA
    ## 5      6          NA     2650.       NA       NA
    ## 6      7          NA     4370        NA       NA

## Bind the thickness to the outlines

This is the step where the two calls meet. We keep every column outline
from call 1 and attach the thickness columns from call 2, matching on
`col_id`. Columns with no sedimentary units simply end up with missing
values.

``` r
column_map <- columns |>
  select(col_id, col_name) |>
  left_join(column_thickness, by = "col_id")
```

It is worth checking that the two calls agree before trusting the map.
Three things can go wrong, and each is easy to count.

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
and 66 columns have an outline but no sedimentary rock. Both are
expected to be small, but they are worth knowing about. Orphan units
usually mean the two calls were filtered differently (for example,
different `projects`), and empty columns will show up as gray on the
map.

## Make the four-panel map

`facet_wrap()` wants one row per column per era, so the last data step
turns the four thickness columns into rows. The outline is repeated for
each era. Thickness varies by orders of magnitude, so we also group it
into bins. A column with no sedimentary rock recorded for an era gets
its own gray category. This matters: “no record” is not the same as
“zero rock”, because a gap could mean the rock was never deposited, was
eroded away, or simply has not been entered in the database yet.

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

The outlines stay in latitude and longitude, and `coord_sf()` projects
them for us. We use a Lambert azimuthal equal-area projection because we
are comparing how much rock covers the map in each panel, and a
projection that stretches high latitudes would exaggerate the northern
columns. The map extent is set by hand in projected meters, so you can
zoom in or out by editing four numbers.

``` r
laea <- "+proj=laea +lat_0=35 +lon_0=-100 +datum=WGS84"
map_xlim <- c(-4000000, 4000000)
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

The theme settings come *after* `theme_bw()`, because a complete theme
added last would overwrite everything set before it.

## What does each era look like?

The map is the quickest summary, but a table helps you compare the
panels. For each era it lists how many columns have any sedimentary
record and how thick the record gets.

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
| Precambrian |                 299 |                1,725 |                25,869 |
| Paleozoic   |                 659 |                2,532 |                24,549 |
| Mesozoic    |                 495 |                1,660 |                20,644 |
| Cenozoic    |                 505 |                  630 |                15,617 |

And here is the thickest column for each era.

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

Some questions to ask of the four panels:

- Which era has the most columns with a record, and which has the most
  gray?
- Where do the thickest columns sit relative to the old, stable interior
  of the continent and its edges?
- Do the thick regions move from one era to the next?

<!-- AUTHOR TODO: after knitting, replace the questions above or add a short paragraph with what you see in the figure and table. Nothing in this draft interprets the actual results yet. -->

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
- **Double counting** is handled by taking the thickest stack of units
  in each section. Separate sections of one column that cover the same
  span of time are still added together. That affects very little rock
  (under about 1% of the total), but it is not zero.
- **Gray is not zero.** It means no sedimentary rock is recorded for
  that era in the database.

## Try it yourself

Everything above can be changed with a single edit:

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
you can use. If you make a map from this, I would like to see it.
