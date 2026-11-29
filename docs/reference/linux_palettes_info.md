# Overview of the linuxcolors palettes

Overview of the linuxcolors palettes

## Usage

``` r
linux_palettes_info()
```

## Value

A data frame with one row per palette and the columns `palette`, `type`
(`"qualitative"`, `"sequential"` or `"diverging"`), `n` (number of
stored colours; the maximum for qualitative palettes) and `description`.

## Examples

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
