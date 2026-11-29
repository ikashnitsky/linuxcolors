# ggplot2 colour and fill scales from linuxcolors palettes

Apply a
[linuxcolors_palettes](https://ikashnitsky.github.io/linuxcolors/reference/linuxcolors_palettes.md)
palette to the `colour` or `fill` aesthetic. The scale type follows the
palette type: qualitative palettes give discrete scales; sequential and
diverging palettes give continuous scales by default and can also be
used for ordered discrete data with `discrete = TRUE`.

## Usage

``` r
scale_colour_linux(
  palette = "main",
  discrete = NULL,
  reverse = FALSE,
  midpoint = NULL,
  aesthetics = "colour",
  ...
)

scale_color_linux(
  palette = "main",
  discrete = NULL,
  reverse = FALSE,
  midpoint = NULL,
  aesthetics = "colour",
  ...
)

scale_fill_linux(
  palette = "main",
  discrete = NULL,
  reverse = FALSE,
  midpoint = NULL,
  aesthetics = "fill",
  ...
)
```

## Arguments

- palette:

  Name of a palette in
  [linuxcolors_palettes](https://ikashnitsky.github.io/linuxcolors/reference/linuxcolors_palettes.md);
  see
  [`linux_palettes_info()`](https://ikashnitsky.github.io/linuxcolors/reference/linux_palettes_info.md).

- discrete:

  Use a discrete scale? Defaults to `TRUE` for qualitative palettes and
  `FALSE` otherwise. Qualitative palettes cannot be used for continuous
  data, because interpolating between categorical colours produces an
  unordered, misleading colour map.

- reverse:

  If `TRUE`, reverse the palette.

- midpoint:

  For continuous scales: data value mapped to the centre of the palette.
  Set it for diverging palettes so that the light centre marks a
  meaningful reference value (e.g. `0`, or a baseline). `NULL` (default)
  maps the data range linearly onto the palette. For transformed scales,
  give the midpoint on the transformed scale.

- aesthetics:

  The aesthetic(s) the scale applies to.

- ...:

  Further arguments passed to
  [`ggplot2::discrete_scale()`](https://ggplot2.tidyverse.org/reference/discrete_scale.html)
  or
  [`ggplot2::continuous_scale()`](https://ggplot2.tidyverse.org/reference/continuous_scale.html),
  e.g. `name`, `limits`, `breaks`, `guide`.

## Value

A ggplot2 scale.

## See also

[`linux_colors()`](https://ikashnitsky.github.io/linuxcolors/reference/linux_colors.md)
to get the colours themselves.

## Examples

``` r
library(ggplot2)

# Qualitative palette for groups
ggplot(mtcars, aes(wt, mpg, colour = factor(cyl))) +
  geom_point(size = 3) +
  scale_colour_linux()


# Sequential palette for a continuous variable
ggplot(faithfuld, aes(waiting, eruptions, fill = density)) +
  geom_raster() +
  scale_fill_linux("distrohop")


# Diverging palette centred at a meaningful value
ggplot(mtcars, aes(wt, mpg, colour = mpg - mean(mpg))) +
  geom_point(size = 3) +
  scale_colour_linux("fedora_redhat", midpoint = 0)


# Sequential palette for an ordered factor
ggplot(diamonds, aes(carat, price, colour = cut)) +
  geom_point(alpha = 0.5) +
  scale_colour_linux("ubuntu", discrete = TRUE)
```
