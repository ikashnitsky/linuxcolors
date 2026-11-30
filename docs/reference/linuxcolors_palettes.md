# Colour palettes inspired by Linux distributions

Palettes built from the identity colours of Linux distributions (see
[linux_distro_colors](https://ikashnitsky.phd/linuxcolors/reference/linux_distro_colors.md))
and designed to follow the best practices of scientific colour use
(Crameri, Shephard & Heron 2020): perceptually ordered and uniform,
readable in greyscale, and friendly to people with colour-vision
deficiency (CVD).

## Usage

``` r
linuxcolors_palettes
```

## Format

A named list of character vectors of hex colours. Use
[`linux_palettes_info()`](https://ikashnitsky.phd/linuxcolors/reference/linux_palettes_info.md)
to see the type of each palette.

## Details

### Qualitative (for categories; never interpolated)

- `main` (8 colours) – the default. Pop!\_OS, MX Linux, CachyOS, Debian,
  Arch Linux, EndeavourOS, Void Linux and Ubuntu, chosen among the brand
  colours of
  [linux_distro_colors](https://ikashnitsky.phd/linuxcolors/reference/linux_distro_colors.md)
  to maximise the worst-case CIEDE2000 distance under normal vision,
  deuteranopia, protanopia and tritanopia (minimum 13.3; for comparison,
  the 8 Okabe-Ito colours without black reach 6.4). Colours are ordered
  so that the first *k* are as distinct as possible for every *k*.

- `neon` (5 colours) – bright colours (CIE L\* \>= 50) for dark
  backgrounds: Ubuntu, KDE Neon, Ubuntu light aubergine, CachyOS and
  Linux Mint.

### Sequential (dark to light; CIE L\* linear from 10 to 95)

- `ubuntu` – dark aubergine, aubergine, orange, amber, cream.

- `arch` – navy to ice blue through Arch Linux blue.

- `mint` – pine to pale lime through Manjaro and Linux Mint greens.

- `distrohop` – multi-hue (navy, blue, teal, green, amber), in the
  spirit of *batlow* and *viridis*.

### Diverging (light centre; arms with mirrored L\* from 96 to 25)

- `fedora_redhat` – Fedora blue to Red Hat red.

- `pop` – Pop!\_OS teal to Pop!\_OS amber.

- `ubuntu_mint` – Ubuntu aubergine to Linux Mint green.

The sequential and diverging palettes are stored as 11 nodes and
interpolated in the OKLab colour space; brand colours set their hue and
chroma, while their lightness is re-computed to obey the rules above.
The generating script is `data-raw/palettes.R` in the package sources.

## References

Crameri, F., Shephard, G.E. & Heron, P.J. (2020). The misuse of colour
in science communication. *Nature Communications*, 11, 5444.
[doi:10.1038/s41467-020-19160-7](https://doi.org/10.1038/s41467-020-19160-7)

## See also

[`linux_colors()`](https://ikashnitsky.phd/linuxcolors/reference/linux_colors.md)
to extract colours,
[`scale_colour_linux()`](https://ikashnitsky.phd/linuxcolors/reference/scale_colour_linux.md)
for ggplot2 scales,
[`show_linux_palettes()`](https://ikashnitsky.phd/linuxcolors/reference/show_linux_palettes.md)
to preview the palettes.

## Examples

``` r
linuxcolors_palettes$main
#>     Pop!_OS    MX Linux     CachyOS      Debian  Arch Linux EndeavourOS 
#>   "#FAA41A"   "#243365"   "#00D2CF"   "#A80030"   "#1793D1"   "#7B2FBE" 
#>  Void Linux      Ubuntu 
#>   "#478061"   "#E95420" 
names(linuxcolors_palettes)
#> [1] "main"          "neon"          "ubuntu"        "arch"         
#> [5] "mint"          "distrohop"     "fedora_redhat" "pop"          
#> [9] "ubuntu_mint"  
```
