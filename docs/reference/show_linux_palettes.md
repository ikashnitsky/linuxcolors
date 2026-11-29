# Preview linuxcolors palettes

Draws every palette (or a selection) as a row of colour swatches using
base graphics.

## Usage

``` r
show_linux_palettes(palettes = NULL, type = NULL, n = NULL)
```

## Arguments

- palettes:

  Character vector of palette names. Defaults to all palettes, or all
  palettes of the given `type`.

- type:

  Optional palette type(s) to show: `"qualitative"`, `"sequential"`
  and/or `"diverging"`.

- n:

  Number of colours for sequential and diverging palettes. `NULL`
  (default) draws a smooth ramp; qualitative palettes always show all
  their colours.

## Value

The names of the palettes shown, invisibly.

## Examples

``` r
show_linux_palettes()

show_linux_palettes(type = "sequential", n = 7)
```
