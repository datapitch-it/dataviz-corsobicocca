# Module 8 · Accessibility checklist

Run these checks on every chart before you publish it (pill M8.06, «Accessibility in practice»). The thresholds come from the Web Content Accessibility Guidelines (WCAG) of the W3C, written for web content: in this course, use them as a reference for your charts, not as a rule.

In the course materials, designing for an audience means that you always account for other people's way of perceiving and making sense of the world: charts that are colour-blind friendly, alternative text and descriptions for screen readers, legends, annotations and references, and attention to socio-cultural factors.

## 1. Contrast

- [ ] List the pairs of colours in your chart: the text, the lines and the shapes, each against the colours next to it.
- [ ] Check each pair in a contrast checker, for example the **WebAIM Contrast Checker**: https://webaim.org/resources/contrastchecker/
  In its words: «Enter a foreground and background color in RGB hexadecimal format or choose a color using the Color Picker.» It gives a result for normal text, large text and graphical objects, and its colour picker has an eye dropper that reads a colour from your screen.
- [ ] Text: at least 4.5 to 1; large text (18 points, or 14 points in bold): at least 3 to 1. The ratio is not rounded: «4.499:1 would not meet the 4.5:1 threshold». Source: WCAG 2.2, «Contrast (Minimum)»: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum
- [ ] The parts of the chart you need to understand it, «such as each line in a graph»: at least 3 to 1 against the colours next to them. Source: WCAG 2.2, «Non-text Contrast»: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast

## 2. Colour

- [ ] Colour is never the only visual way to convey information: add a shape or a label. In the words of WCAG: «Use information in addition to color, such as shape or text, to convey meaning.» Source: WCAG 2.2, «Use of Color»: https://www.w3.org/WAI/WCAG22/Understanding/use-of-color
- [ ] No red against green. An article by Knight Lab, linked in the course materials, warns that «the default color schemes designers might use — like green for positive values and red for negative values — tend to cause problems for colorblind readers»: https://knightlab.northwestern.edu/2016/07/18/three-tools-to-help-you-make-colorblind-friendly-graphics/
- [ ] A colour-blind safe palette. The same article: «Start by using the color schemes on ColorBrewer, which gives you sequential, diverging, and categorical (sometimes called binary) palettes that are colorblind safe»; and «Sometimes you can get away with using a single hue and varying its lightness.» ColorBrewer: https://colorbrewer2.org/
- [ ] Check your work before you publish. Datawrapper, for example, can «simulate every chart, map, and table you create for three types of colorblindness»: https://www.datawrapper.de/docs/automatic-colorblind-check

## 3. Alternative text

For charts, the W3C asks for «a two-part text alternative». Source: W3C, Images Tutorial, «Complex Images»: https://www.w3.org/WAI/tutorials/images/complex/

- [ ] A short description that identifies the chart and, where needed, says where the long description is. The W3C example: «Bar chart showing monthly and total visitors for the first quarter 2025 for sites 1 to 3».
- [ ] A long description: «a textual representation of the essential information conveyed by the image», for example the values at the start and at the end, and how the gap changes.
- [ ] «Make long descriptions available to everyone», not only to screen readers.
- [ ] Summarise the chart in your text too: «It is also good practice to refer to and summarize more complex images from the accompanying text.»

## The standard

- **Web Content Accessibility Guidelines (WCAG) 2.2** (W3C): https://www.w3.org/TR/WCAG22/
