# Old Standard font family

Old Standard is Alexey Kryukov's revival of the roman that most books were printed in around 1900. This is the family in eight styles: Old Standard's own Regular and Bold, each with its italic, and four heavier ones made from them, a SemiBold and an ExtraBold, each with an italic.

The heavier styles were made for music, where the words stand beside stave lines, stems and noteheads, and Old Standard's thin strokes are too faint. They're just as useful for any other text that's small or has to be darker.

| Style | Weight | File | |
| --- | --- | --- | --- |
| Regular | 400 | `OldStandard-Regular.otf` | Old Standard 2.7, unchanged |
| Italic | 400 | `OldStandard-Italic.otf` | Old Standard 2.7, unchanged |
| **SemiBold** | 600 | `OldStandard-SemiBold.otf` | New, made from the Regular |
| **SemiBold Italic** | 600 | `OldStandard-SemiBoldItalic.otf` | New, made from the Italic |
| Bold | 700 | `OldStandard-Bold.otf` | Old Standard 2.7, unchanged |
| Bold Italic | 700 | `OldStandard-BoldItalic.otf` | Old Standard 2.7, unchanged |
| **ExtraBold** | 800 | `OldStandard-ExtraBold.otf` | New, made from the Bold |
| **ExtraBold Italic** | 800 | `OldStandard-ExtraBoldItalic.otf` | New, made from the Bold Italic |

Old Standard itself is maintained by Robert Alessi and Antonis Tsolomitis and published [on CTAN](https://ctan.org/pkg/oldstandard), and that's where to look for new versions of its own four styles. The four new ones aren't part of that package, so any faults in them are mine, not theirs.

## How it came about

In December 2026 I was looking for a text font for [Ooloi](https://www.ooloi.org), the music notation software I'm writing. Times is so common that nobody sees it any more. I wanted something slightly old-fashioned, a serif that could have stood in a score by Strauss or Schönberg, and the search led to [Old Standard](https://www.ooloi.org/home/old-standard). It's contemporary with many of the plates I take as models, it has Greek and Cyrillic as well as Latin, and it's free.

It's also light. Roland Gurt, who knows the old plates, pointed out that a font's regular weight is mostly thinner than what suits a well-balanced page of music, and that a medium or a semibold may do better. A few days later came another pointer from Roland, to Old Music Standard.

Djuro Zivkovic made Old Music Standard and [shared it on NOTATIO](https://notat.io/viewtopic.php?t=786), the forum for music notation, in 2021. It's Old Standard with heavier strokes, for expression marks and the other words of a score, and with the italic f redrawn to look like the forte of the music. He had seen what Old Standard needed to be usable for music, and the engravers on the forum took to it at once.

In typographical terms, what he had made was a SemiBold. That gave me the idea of doing it properly, as a complete family: a SemiBold and an ExtraBold, each with an italic, named as Old Standard's own styles are and with every character they have. The new styles are made afresh from Old Standard and nothing is copied from Old Music Standard's files, but the idea of a heavier Old Standard for music, with an f to match, is his.

I've decided to bundle the whole family with Ooloi and to make it the default font for text there. It has a home of its own here because it's useful outside Ooloi too, and not only for music.

Peter Bengtson

## Installing and choosing the styles

Install the eight `.otf` files as you would any other fonts. Some programs then show all of them under Old Standard. Those that only know four styles to a family should show three families: Old Standard, Old Standard SemiBold and Old Standard ExtraBold.

The bold that goes with the SemiBold is the ExtraBold. Choose it by name: a program's button for bold doesn't lead to it from the SemiBold.

If you already have Old Standard installed, you only need the four new files. Google Fonts' Old Standard TT is another build, with a family name of its own, so it doesn't join these.

## How the new styles differ from Old Standard

- **The strokes** are thicker, by 26 thousandths of the em in the SemiBold and the ExtraBold, 30 in the SemiBold Italic and 20 in the ExtraBold Italic. The baseline, the x-height, the capitals and the descenders are where they were.
- **The space between the letters** is Old Standard's own in the SemiBold and its italic. In the ExtraBold and its italic the letters stand closer, by half of what the strokes have gained.
- **The accents** keep Old Standard's distance from their letters, so they reach a little higher above a letter and a little lower below it.
- **The italic f** is drawn after the forte of Steinberg's Bravura, with a thinner stem. Two or more f's in a row share one bar, however many they are.

Each new style has every character and every typographic feature of the style it's made from, small capitals among them.

## What isn't finished

- In some characters the thicker strokes, or two accents side by side, have come too close or met. This concerns 661 characters in one style or more, 182 of them in common use.
- ♭, ♯ and ♮ are missing, as they are in Old Standard.
- The new styles still state Old Standard's version number, 2.7a, and its line height.

## Licence

The fonts are under the SIL Open Font License 1.1. You may use them for anything, print with them, embed them in documents, change them and pass them on, but not sell them by themselves. [`OFL.txt`](OFL.txt) has the licence and the copyright notices, and has to go with the fonts wherever they go. [`FONTLOG.txt`](FONTLOG.txt) has the history of Old Standard, with the new styles at the top.

## Credits

- **Alexey Kryukov** designed Old Standard.
- **Robert Alessi** and **Antonis Tsolomitis** have revised and extended it since, and maintain it.
- **Djuro Zivkovic** made Old Music Standard, the inspiration for the new styles.
- **Roland Gurt** saw that text in music needs more weight, and pointed the way to Old Music Standard.
- **Steinberg Media Technologies** made Bravura, whose forte the new italic f comes from.
