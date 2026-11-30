# Using linuxcolors

`linuxcolors` turns the brand colours of popular Linux distributions
(Ubuntu orange, Arch blue, Fedora blue, Debian red, Linux Mint green,
and more) into palettes for data visualisation. Rather than treating
brand colours as an arbitrary grab-bag, the palettes are constructed to
follow scientific colour map best practices (Crameri, Shephard & Heron
2020):

- **Perceptually ordered**: lightness ($`L^*`$) increases linearly and
  monotonically in sequential palettes, and is mirrored around a light,
  neutral centre in diverging palettes.
- **Perceptually uniform**: continuous palettes are interpolated in the
  OKLab colour space so equal data steps correspond to equal perceptual
  steps.
- **Colour-vision-deficiency (CVD) friendly**: qualitative palettes are
  selected to maximise worst-case CIEDE2000 distance across normal
  vision, deuteranopia, protanopia, and tritanopia.
- **Readable in greyscale**: linear lightness ensures sequential and
  diverging order survives black-and-white printing.

``` r

library(linuxcolors)
library(ggplot2)

theme_set(theme_minimal(base_size = 12))
```

## Discovering available palettes

Use
[`linux_palettes_info()`](https://ikashnitsky.phd/linuxcolors/reference/linux_palettes_info.md)
to inspect all palettes, their type (`"qualitative"`, `"sequential"`, or
`"diverging"`), stored colour count, and description:

``` r

linux_palettes_info()
#>         palette        type  n
#> 1          main qualitative  8
#> 2          neon qualitative  5
#> 3        ubuntu  sequential 11
#> 4          arch  sequential 11
#> 5          mint  sequential 11
#> 6     distrohop  sequential 11
#> 7 fedora_redhat   diverging 11
#> 8           pop   diverging 11
#> 9   ubuntu_mint   diverging 11
#>                                              description
#> 1 Default; 8 CVD-robust distro colours, best-first order
#> 2                    Bright colours for dark backgrounds
#> 3                           Aubergine to orange to cream
#> 4                               Navy to Arch blue to ice
#> 5                        Pine to Mint green to pale lime
#> 6                    Multi-hue: navy, teal, green, amber
#> 7                            Fedora blue <-> Red Hat red
#> 8                         Pop!_OS teal <-> Pop!_OS amber
#> 9                  Ubuntu aubergine <-> Linux Mint green
```

You can preview all palettes at once, or filter by `type`, with
[`show_linux_palettes()`](https://ikashnitsky.phd/linuxcolors/reference/show_linux_palettes.md):

``` r

show_linux_palettes()
```

![](linuxcolors_files/figure-html/show-all-1.png)

## Extracting colours directly

[`linux_colors()`](https://ikashnitsky.phd/linuxcolors/reference/linux_colors.md)
(also aliased as
[`linux_colours()`](https://ikashnitsky.phd/linuxcolors/reference/linux_colors.md))
returns a character vector of hex colours:

- For **qualitative** palettes (`main`, `neon`), it returns the first
  `n` colours in their optimised order. Requesting more colours than the
  palette contains raises an error, because blending categorical colours
  destroys their distinctness.
- For **sequential** and **diverging** palettes, it samples `n` colours
  evenly in OKLab space.

``` r

# First 4 colours of the default qualitative palette
linux_colors("main", 4)
#> [1] "#FAA41A" "#243365" "#00D2CF" "#A80030"

# 5 evenly spaced colours from a sequential palette
linux_colors("ubuntu", 5)
#> [1] "#37062C" "#7C236E" "#D8464B" "#FE9D22" "#FEF0CD"

# Reversed diverging palette
linux_colors("fedora_redhat", 7, reverse = TRUE)
#> [1] "#7E0000" "#E51A11" "#FF9383" "#F3F3F3" "#79B8E5" "#2D78B3" "#233A6A"
```

If you need a palette *function* `f(n)` (for example, to pass to base R
graphics or custom scale constructors), use
[`linux_palette()`](https://ikashnitsky.phd/linuxcolors/reference/linux_colors.md):

``` r

pal <- linux_palette("arch")
barplot(1:6, col = pal(6), border = NA, main = "Arch sequential palette (n = 6)")
```

![](linuxcolors_files/figure-html/palette-fn-1.png)

## Using palettes in ggplot2

[`scale_colour_linux()`](https://ikashnitsky.phd/linuxcolors/reference/scale_colour_linux.md)
(alias
[`scale_color_linux()`](https://ikashnitsky.phd/linuxcolors/reference/scale_colour_linux.md))
and
[`scale_fill_linux()`](https://ikashnitsky.phd/linuxcolors/reference/scale_colour_linux.md)
automatically choose a discrete or continuous scale based on the palette
type.

### Qualitative scales

The default palette `"main"` provides 8 maximally distinct colours:

``` r

ggplot(penguins, aes(flipper_len, body_mass, colour = species)) +
  geom_point(size = 2.2, alpha = 0.85, na.rm = TRUE) +
  scale_colour_linux() +
  labs(
    title = "Palmer Penguins by species",
    x = "Flipper length (mm)",
    y = "Body mass (g)",
    colour = "Species"
  )
```

![](linuxcolors_files/figure-html/ggplot-qualitative-1.png)

For dark backgrounds, `"neon"` provides 5 bright colours
($`L^* \ge 50`$: Ubuntu, KDE Neon, Ubuntu light aubergine, CachyOS, and
Linux Mint):

``` r

mpg5 <- subset(mpg, class %in% c("compact", "midsize", "pickup", "subcompact", "suv"))
ggplot(mpg5, aes(displ, hwy, colour = class)) +
  geom_point(size = 2, alpha = 0.9) +
  scale_colour_linux("neon") +
  theme_dark(base_size = 12) +
  theme(
    plot.background = element_rect(fill = "#1a1a2e", colour = NA),
    panel.background = element_rect(fill = "#16213e", colour = NA),
    text = element_text(colour = "grey90"),
    axis.text = element_text(colour = "grey75"),
    legend.background = element_rect(fill = "#1a1a2e", colour = NA)
  ) +
  labs(title = "Fuel economy by vehicle class (neon palette)")
```

![](linuxcolors_files/figure-html/ggplot-neon-1.png)

### Sequential scales

Sequential palettes (`"ubuntu"`, `"arch"`, `"mint"`, `"distrohop"`) map
continuous quantities from dark to light:

``` r

ggplot(faithfuld, aes(waiting, eruptions, fill = density)) +
  geom_raster() +
  scale_fill_linux("distrohop") +
  coord_cartesian(expand = FALSE) +
  labs(
    title = "Old Faithful eruption density",
    x = "Waiting time (min)",
    y = "Eruption duration (min)",
    fill = "Density"
  )
```

![](linuxcolors_files/figure-html/ggplot-sequential-1.png)

They can also be used for ordered categorical variables by setting
`discrete = TRUE`:

``` r

ggplot(diamonds, aes(cut, fill = clarity)) +
  geom_bar(position = "fill") +
  scale_fill_linux("ubuntu", discrete = TRUE) +
  labs(
    title = "Diamond clarity across cut quality",
    x = "Cut",
    y = "Proportion",
    fill = "Clarity"
  )
```

![](linuxcolors_files/figure-html/ggplot-ordered-1.png)

### Diverging scales

Diverging palettes (`"fedora_redhat"`, `"pop"`, `"ubuntu_mint"`) have a
light neutral centre and mirrored lightness on both arms. Set `midpoint`
so the centre aligns with a meaningful reference value, such as `0`:

``` r

states <- map_data("state")
us_frost <- data.frame(
  region = tolower(rownames(state.x77)),
  frost_diff = state.x77[, "Frost"] - mean(state.x77[, "Frost"])
)

ggplot(us_frost, aes(map_id = region, fill = frost_diff)) +
  geom_map(map = states, colour = "grey40", linewidth = 0.2) +
  expand_limits(x = states$long, y = states$lat) +
  coord_quickmap() +
  scale_fill_linux(
    "fedora_redhat",
    midpoint = 0,
    reverse = TRUE,
    name = "Frost days\nvs US mean"
  ) +
  theme_void(base_size = 12) +
  labs(title = "Mean annual frost days relative to the US average")
```

![](linuxcolors_files/figure-html/ggplot-diverging-1.png)

## Raw distribution brand colours

When you are plotting data *about* Linux distributions themselves and
want each distribution’s exact identity colour, use the named vector
`linux_distro_colors` directly with
[`scale_colour_manual()`](https://ggplot2.tidyverse.org/reference/scale_manual.html)
or
[`scale_fill_manual()`](https://ggplot2.tidyverse.org/reference/scale_manual.html):

``` r

distros <- c("Ubuntu", "Arch Linux", "Fedora", "Debian", "Linux Mint", "Pop!_OS")
df <- data.frame(
  distro = factor(distros, levels = rev(distros)),
  hex = unname(linux_distro_colors[distros])
)

ggplot(df, aes(x = 1, y = distro, fill = distro)) +
  geom_col(width = 0.65, show.legend = FALSE) +
  geom_text(aes(label = hex), hjust = -0.15, size = 3.6) +
  scale_fill_manual(values = linux_distro_colors) +
  scale_x_continuous(limits = c(0, 1.35), expand = c(0, 0)) +
  theme_void(base_size = 12) +
  theme(axis.text.y = element_text(hjust = 1, margin = margin(r = 6))) +
  labs(title = "Selected Linux distribution brand colours")
```

![](linuxcolors_files/figure-html/distro-colors-1.png)
