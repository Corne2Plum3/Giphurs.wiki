_I should improve this page..._

I added colors to every glyphs in the .sfd file sources, telling the way they are built.

(Numbers after the color name are the Hue value in HSV/HSL).

**Tells about the outline width of the character:**

Because lowercase and uppercase don't have the same line width (here's the guidelines for weight 400 (Regular):
|         |Horizontal line|Vertical line|
|---------|---------------|-------------|
|Lowercase|            180|          160|
|Uppercase|            190|          168|
|Exponent |           ~143|         ~126|


* **Green [120]**: built as a lowercase character.
* **Cyan [180]**: built as a uppercase character.
* **Orange [30]**: built as a exponent character.
* **Red pink [330]**: built as a "outline character" (e.g. U+21E6).
* **Yellow [60]**: is an accent.
* **Red [0]**: Other **(TODO: Describe how they are built in Fontforge glyph comments)**

**Tells about how the character is built:**
* **Blue [240]**: accented glyph built automatically.
* **Light blue [210]**: accented glyph but has to be built manually (to get rid of FontForge kerning issues for example if it was built automatically).
* **Deep purple [270]**: Composition of severeal characters **(has to be defined clearly)**.
* **Purple [285]**: Stolen from [DejaVu Sans](https://www.fontsquirrel.com/fonts/dejavu-sans)
* **Pink [300]**: Stolen from [Noto Sans](https://fonts.google.com/noto/specimen/Noto+Sans) or [Noto Sans Math](https://fonts.google.com/noto/specimen/Noto+Sans+Math).