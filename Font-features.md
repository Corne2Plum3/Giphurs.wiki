# Font features

Updated to version **v3.000**.

## Character variants and stylistic sets

These features are used to change the appearance of one or several glyphs at the same time. See image above for an example of all of them. You can combine several of these features. Some stylistic sets enable several character variants.

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/feature_glyph_variant.png?raw=true)

### `cv01`-`cv29`: character variants

These features allow to replace a single glyph (and the glyph built upon them), as shown in the picture above.
> [!TIP]
> The individual character variants (`cv`) have higher priority than stylistic sets (`ss`).

### `ss01`: Alternative digits set A

Enables `cv01`, `cv02`, `cv03`, `cv04`, `cv05`, `cv06`, `cv07`, `cv08`, `cv09` and `cv10` at the same time.

### `ss02`: Alternative digits set B

Enables `cv01`, `cv02`, `cv03`, `cv04`, `cv05`, `cv06`, `cv07`, `cv08`, `cv09` and `cv10` at the same time.

### `ss03`: Alternatives uppercases

Enables all character variants features related to uppercase glyphs. At the moment this paragraph is written, `cv21`, `cv22`, `cv27` and `cv29` are being enabled.

### `ss04`: Alternatives lowercases

Enables character variants `cv` features related to lowercase glyphs. At the moment this paragraph is written, `cv23`, `cv24`, `cv25` and `cv28` are being enabled.

### `ss05`: Alternative currency signs

Uses an alternative version of some currency signs (the 8 glyphs affected are shown in the image above).

### `ss06`: Serif on digit 1

Adds a horizontal bar below digit 1. Exponents-like characters, fractions and enclosed numbers are also affected.

Can be used with: `cv07`/`ss07` or `cv11`/`ss02` ; `onum`; `pnum` or `tnum` ; `sups` or `subs` or `numr` or `dnom`

### `ss07`: Serif on digit 7

Add a small vertical bar on the top left of digit 7.

Can be used with: `cv07`/`ss07` or `cv17`/`ss02` ; `onum`; `pnum` or `tnum` ; `sups` or `subs` or `numr` or `dnom`

### `ss08`: f ligatures

Enables additional ligatures with the latin letter f (if ligatures are supported).

Works with *ff*, *fi*, *fj*, *fl*, *ft*, *ffi*, *ffj*, *ffl* and *fft*.

### `ss09`: Bulgarian forms

Changes the appearance of some cyrillic glyphs, intended to be used in a bulgarian context if `locl` features is not supported.

### `ss10`: Serbian forms

Changes the appearance of some cyrillic glyphs, intended to be used in a serbian context if `locl` features is not supported.

### `ss11`: Macedonian forms

Changes the appearance of some cyrillic glyphs, intended to be used by a macedonians context if `locl` features is not supported.

### `zero`: Dashed zero

Add a diagonal bar inside the digit 0.

## Digits styles

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/feature_digit_style.png?raw=true)

All of these features also work on digits alternates (see previous section), and exponents/superscripts digits as well.

### `onum`: old style feature

Gives a [old style](https://en.wikipedia.org/wiki/Text_figures) for numbers, with digits 0, 1, 2 smaller and 3, 4, 5, 7, 9 going below.

> [!WARNING]
> Using this feature alone makes the digits having a proportional width. If you want every digit to have the same width, yo have to use `tnum` feature as well.

### `pnum`: proportional figures

Makes all digits having a width proportional to their design (= having the same spacing between digits).

### `tnum`: tabular figures

Makes all digits taking the same amount of space, **including exponents** getting the same width as normal sized numbers.

## Exponents styles

These features affects **normal digits** (not already exponents such as `²`) and makes them around 58% of their original size.

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/feature_digit_position.png?raw=true).

> [!WARNING]
> `onum` isn't supported combined with the features from this section.

### `dnom`: denominators digits

Makes digits smaller but keep them at the base line level.

### `numr`: numerators digits

Makes digits smaller and move them so the top of the digits will be on the cap height level.

### `subs`: subscript digits

Makes digits smaller and move them slightly below the base line.

### `sups`: superscript digits

Makes digits smaller and move them slightly above the uppercase glyphs.

## Small caps features

> [!NOTE]
> It is possible to use both of the features in this section at the same time.

### `c2sc`: Small Capitals from Capitals

Turns capitals into [small caps](https://fonts.google.com/knowledge/glossary/small_caps).

### `smcp`: Small Capitals

Turns lowercase characters into [small caps](https://fonts.google.com/knowledge/glossary/small_caps).

## Internal font features

These features should be enabled by default or turned on if needed. You shouldn't have to enable/disable them manually.

* `calt`: contextual ligatures _(for example, `0x0` -> `0×0`)_.
* `ccmp`: replaces composed glyphs by their unicode version _(for example, `A` + `gravecomb` -> `Agrave`)_.
* `kern`: enables the kerning table between glyphs.
* `liga`: stand ligatures _(for example, `->` -> `→`)_.
* `locl`: enable some character variants or stylistic sets depending of the language. Features that can be enabled this way are currently `cv27` and `ss09`-`ss11`.
* `mark`: allows combining accents to correctly attach to glyphs without accents.
* `mkmk`: allows combining accents to correctly attach to glyphs with already an accent.