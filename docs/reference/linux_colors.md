# Extract colours from a linuxcolors palette

`linux_colors()` returns `n` colours from a palette. How the colours are
picked depends on the palette type (see
[`linux_palettes_info()`](https://ikashnitsky.github.io/linuxcolors/reference/linux_palettes_info.md)):

## Usage

``` r
linux_colors(palette = "main", n = NULL, reverse = FALSE)

linux_colours(palette = "main", n = NULL, reverse = FALSE)

linux_palette(palette = "main", reverse = FALSE)
```

## Arguments

- palette:

  Name of a palette in
  [linuxcolors_palettes](https://ikashnitsky.github.io/linuxcolors/reference/linuxcolors_palettes.md).

- n:

  Number of colours. `NULL` (default) returns the palette's stored
  colours (all colours for qualitative palettes, the 11 nodes for
  sequential and diverging palettes).

- reverse:

  If `TRUE`, reverse the order of the colours.

## Value

`linux_colors()`: a character vector of hex colours. `linux_palette()`:
a function of `n`.

## Details

- **qualitative** palettes return their first `n` colours. They are
  never interpolated, because blends of categorical colours are neither
  distinct nor ordered. Asking for more colours than the palette has is
  an error: beyond ~8 categories colour alone cannot keep groups apart,
  so consider faceting, direct labelling, or lumping rare categories.

- **sequential** and **diverging** palettes are sampled evenly along the
  palette, interpolating in the perceptually uniform OKLab colour space.

`linux_palette()` returns the corresponding palette *function*, which
takes `n` and returns `n` colours (the form expected by e.g.
[`ggplot2::discrete_scale()`](https://ggplot2.tidyverse.org/reference/discrete_scale.html)).

## See also

[`show_linux_palettes()`](https://ikashnitsky.github.io/linuxcolors/reference/show_linux_palettes.md),
[`scale_colour_linux()`](https://ikashnitsky.github.io/linuxcolors/reference/scale_colour_linux.md)

## Examples

``` r
linux_colors("main", 3)
#> [1] "#FAA41A" "#243365" "#00D2CF"
linux_colors("ubuntu", 5)
#> [1] "#37062C" "#7C236E" "#D8464B" "#FE9D22" "#FEF0CD"
linux_colors("fedora_redhat", 7, reverse = TRUE)
#> [1] "#7E0000" "#E51A11" "#FF9383" "#F3F3F3" "#79B8E5" "#2D78B3" "#233A6A"

pal <- linux_palette("arch")
pal(4)
#> [1] "#0F1743" "#0B5AAD" "#4AADF0" "#E4F2FF"
```
