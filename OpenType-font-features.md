> [!WARNING]
> This page is outdated (last update **1.000** but is still valid as of **3.000**).

# Numbers related features

## `cv01`-`cv20`: Alternative digits

Each digits has 2 alternatives versions, that can be selected manually. Affect related digits, exponents-like characters, fractions and enclosed numbers (numbers in circles, etc.) are affected.

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/preview_cv01_cv20.png?raw=true)

You should not use 2 characters variants related to the same digits. If you do so, the one with the lowest `cv` number will be used.

You can also use `ss01` and `ss02` (not both) to enable 10 characters variants at the same time, as shown in the picture. It is possible to use `cv` and `ss` at the same time, and then the `cv` features will overwrite the `ss` ones.

Can be used with:
* `onum`
* `pnum` or `tnum`
* `sups`, `subs`, `numr` or `dnom`

## `dnom`: Denominator figures

Turns every digits into their denominator version (the bottom of the digits will be on the base line)

See [`sups`: superscript figures](#sups-superscript-figures).

## `numr`: Denominator figures

Turns every digits into their denominator version (the top of the digits will be on the cap height)

See [`sups`: superscript figures](#sups-superscript-figures).

## `onum`: Old style figures

Applies [old style](https://en.wikipedia.org/wiki/Text_figures) figures to all digits. Exponents-like characters, fractions and enclosed numbers (numbers in circles, etc.) are **NOT** affected.

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/preview_onum.png?raw=true)

Can be used with:
* `cv01`-`cv20` (`ss01`-`ss02`)
* `ss06`, `ss07` and `zero`
* `tnum`

## `pnum`: Proportional figures

Enables [proportional figures](https://www.myfonts.com/pages/fontscom-learning-fontology-level-3-numbers-proportional-vs-tabular-figures) on all digits and exponents-like characters, making the width of numbers related to their drawn width.

This isn't needed when `onum` is used.

Can be used with:
* `cv01`-`cv20` (`ss01`-`ss02`)
* `ss06`, `ss07` and `zero`
* `sups`, `subs`, `numr` or `dnom`

## `ss01`: Alternative digits set 1

Enables `cv01`, `cv02`, `cv03`, `cv04`, `cv05`, `cv06`, `cv07`, `cv08`, `cv09` and `cv10` at the same time.

See [`cv01-cv20`: Alternative digits](#cv01-cv20-alternative-digits)

## `ss02`: Alternative digits set 2

Enables `cv01`, `cv02`, `cv03`, `cv04`, `cv05`, `cv06`, `cv07`, `cv08`, `cv09` and `cv10` at the same time.

See [`cv01-cv20`: Alternative digits](#cv01-cv20-alternative-digits).

## `ss06`: Serif on digit 1

Add a bar below digit 1. Exponents-like characters, fractions and enclosed numbers are also affected.

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/preview_ss06_ss07_zero.png?raw=true)

Can be used with:
* `cv01` or `cv11` (`ss01` or `ss02`)
* `onum`
* `pnum` or `tnum`
* `sups`, `subs`, `numr` or `dnom`

## `ss07`: Serif on digit 7

Add a small vertical bar on the top left of digit 7.

See [`ss06`: Serif on digit 1](#ss06-serif-on-digit-1) for a picuture.

Can be used with:
* `cv07` or `cv17` (`ss01` or `ss02`)
* `onum`
* `pnum` or `tnum`
* `sups`, `subs`, `numr` or `dnom`

## `subs`: Subscript figures

Turns every digits into their subscript version.

See [`sups`: superscript figures](#sups-superscript-figures).

## `sups`: Superscript figures

Turn every digits into their superscript version.

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/preview_sups_subs_numr_dnom.png?raw=true)

Can be used with:
* `cv01`-`cv20` (`ss01`-`ss02`)
* `ss06`, `ss07` and `zero`

## `tnum`: Tabular figures

Enables [tabular figures](https://www.myfonts.com/pages/fontscom-learning-fontology-level-3-numbers-proportional-vs-tabular-figures) on all digits and exponents-like characters, making all digits and exponents having the same width.

Can be used with:
* `cv01`-`cv20` (`ss01`-`ss02`)
* `ss06`, `ss07` and `zero`
* `onum`
* `sups`, `subs`, `numr` or `dnom`

## `zero`: Dashed zero

Add a diagonal bar inside the digit 0.

See [`ss06`: Serif on digit 1](#ss06-serif-on-digit-1) for a picuture.

Can be used with:
* `cv10` or `cv20` (`ss01` or `ss02`)
* `onum`
* `pnum` or `tnum`
* `sups`, `subs`, `numr` or `dnom`

# Other alternatives characters

## `cv21`-`cv26`: Non-numeric characters variants

Change the appearance of some characters (see table below)

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/preview_cv21_cv26.png?raw=true)

It is possible to use `ss03` and `ss04` to enable several characters variants, as shown in the following table:

| Feature | Affected letters | Stylistic Set |
|---|---|---|
|`cv21`| G | `ss03` |
|`cv22`| I, Iota | `ss03` |
|`cv23`| a | `ss04` |
|`cv24`| g | `ss04` |
|`cv25`| u | `ss04` |
|`cv26`| & (ampersand) | - |

Can be used with: `c2sc` and `smcp`

## `ss03`: Alternatives capitals

Enables `cv21` and `cv22` at the same time.

See [`cv21`-`cv26`: Non-numeric characters variants](#cv21-cv26-non-numeric-characters-variants).

## `ss04`: Alternatives small letters

Enables `cv23`, `cv24` and `cv25` at the same time.

See [`cv21`-`cv26`: Non-numeric characters variants](#cv21-cv26-non-numeric-characters-variants).

## `ss05`: Alternative currency signs

Use an alternative version of some currency signs (all of 8), as shown in the image below.

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/preview_ss05.png?raw=true)

# Small caps

## `c2sc`: Small Capitals from Capitals

Turns capitals into [small caps](https://fonts.google.com/knowledge/glossary/small_caps).

Can be used with `smcp`.

## `smcp`: Small Capitals

Turns lowercase characters into [small caps](https://fonts.google.com/knowledge/glossary/small_caps).

Can be used with `c2sc`.

# Miscellaneous features

## `ss08`: f ligatures

Enables additionnal ligatures with the latin letter f (if ligatures are supported).

![image](https://github.com/Corne2Plum3/Giphurs/blob/master/documentation/preview_ss08.png?raw=true)

Works with *ff*, *fi*, *fj*, *fl*, *ft*, *ffi*, *ffj*, *ffl* and *fft*.
