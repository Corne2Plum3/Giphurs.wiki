> [!WARNING]
> This page is outdated.

List of glyphs which doesn't have a fixed unicode value **on the source files**, as of version **1.0.0**.

1. Small caps (`.sc`)
2. Default digits `.pnum`, `.tnum`, `.onum`, `.onum.tnum`
3. Default digits `.numr` and `.dnom`
4. Default exponents (`.superior`, `.subscript`, `.numr`, `.dnom`) with `.pnum`
5. Default exponents (`.superior`, `.subscript`, `.numr`, `.dnom`) with `.tnum`
6. Digits variants (`.cv01`-`.cv20`) with:
    * no suffix
    * `.pnum`
    * `.tnum`
    * `.onum`
    * `.onum.tnum`
    * `.superior`, `.subscript`, `.numr`, `.dnom` with
        * nothing
        * `.pnum`
        * `.tnum`
7. Enclosed numbers and fractons with 1 or 2 variants (`cv01`-`cv20`).
8. Letters variants `cv21`-`cv25`, with eventually related small caps.
9. `cv26`
10. `ss05`
11. `ss06` for default digit, `cv01` and `cv11`, with:
    * no suffix
    * `.pnum`
    * `.tnum`
    * `.onum`
    * `.onum.tnum`
    * `.superior`, `.subscript`, `.numr`, `.dnom` with
        * no suffix
        * `.pnum`
        * `.tnum`
12. Enclosed numbers and fractons with a digit 1 (`ss06` enabled):
    * There's only the digit 1: no cv, `cv01` and `cv11` with `ss06` enabled.
    * There's 2 differents digits:
        * Digit 1: with no cv, `cv01` and `cv11` with `ss06` enabled.
        * Other digit: no cv, `cv(n)` and `cv(n+10)`
13. `ss07` for default digit, `cv07` and `cv17`, with:
    * no suffix
    * `.pnum`
    * `.tnum`
    * `.onum`
    * `.onum.tnum`
    * `.superior`, `.subscript`, `.numr`, `.dnom` with
        * no suffix
        * `.pnum`
        * `.tnum`
14. Enclosed numbers and fractons with a digit 7 (`ss07` enabled):
    * There's only the digit 7: no cv, `cv07` and `cv17` with `ss07` enabled.
    * There's 2 differents digits:
        * Digit 7: with no cv, `cv01` and `cv11` with `ss06` enabled.
        * Other digit: no cv, `cv(n)` and `cv(n+10)`, with eventually `ss06` enabled AND disabled.
15. `zero` for default digit, `cv10` and `cv20`, with:
    * no suffix
    * `.pnum`
    * `.tnum`
    * `.onum`
    * `.onum.tnum`
    * `.superior`, `.subscript`, `.numr`, `.dnom` with
        * no suffix
        * `.pnum`
        * `.tnum`
16. Enclosed numbers and fractons with a digit 0 (`zero` enabled):
    * There's only the digit 0: no cv, `cv10` and `cv20` with `zero` enabled.
    * There's 2 differents digits:
        * Digit 0: with no cv, `cv10` and `cv20` with `zero` enabled.
        * Other digit: no cv, `cv(n)` and `cv(n+10)`, with eventually `ss06` or `ss07` enabled AND disabled.
17. `.centered` glyphs
18. dotless i and j
