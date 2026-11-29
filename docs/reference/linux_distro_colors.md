# Brand colours of Linux distributions

A named vector with the primary (and some secondary) identity colours of
popular Linux distributions. These are the raw ingredients of
[linuxcolors_palettes](https://ikashnitsky.github.io/linuxcolors/reference/linuxcolors_palettes.md).
Use them when you need a *specific* distro's colour, e.g. to colour a
chart about the distros themselves.

## Usage

``` r
linux_distro_colors
```

## Format

A named character vector of hex colours.

## Details

The values were compiled from public logos and brand material and are
approximate; they are not endorsed by the respective projects.

## See also

[linuxcolors_palettes](https://ikashnitsky.github.io/linuxcolors/reference/linuxcolors_palettes.md)
for palettes designed for data visualisation.

## Examples

``` r
linux_distro_colors[c("Ubuntu", "Arch Linux", "Fedora")]
#>     Ubuntu Arch Linux     Fedora 
#>  "#E95420"  "#1793D1"  "#0B57A4" 
```
