# Old Standard font family

[Old Standard](https://ctan.org/pkg/oldstandard) is Alexey Kryukov's revival of the roman that most books were printed in around 1900. This is the family in eight styles: Old Standard's own Regular and Bold, each with its italic, and four heavier ones made from them, a SemiBold and an ExtraBold, each with an italic.

![The eight styles, each named in itself: Regular, Italic, SemiBold, SemiBold Italic, Bold, Bold Italic, ExtraBold and ExtraBold Italic](img/eight-styles.png)

The heavier styles were made for music, where the words stand beside stave lines, stems and noteheads, and Old Standard's thin strokes are too faint. They're inspired by Đuro Živković's [Old Music Standard](https://notat.io/viewtopic.php?t=786).

They're for typographers as much as for engravers. Old Standard has never had a SemiBold, and its Regular is light for captions, footnotes and other small text. The new styles have the same Greek and Cyrillic, small capitals and other features as the ones they're made from, so they can be used wherever Old Standard can.

![The first line of Schubert's Der Leiermann twice, with its words in Old Standard's own styles, and in the SemiBold, the SemiBold Italic and the ExtraBold](img/in-music.png)

![The letters a, e and g enlarged, and a text at 10 and 7.5 points, in the Regular and in the SemiBold](img/small-text.png)

The ExtraBold is for titles, and for words that have to be very small, such as the lyrics of a full score. At 7.5 points its stems are as thick on paper as the SemiBold's at 10.9, and at the same size a line of the one takes up almost exactly as much room as a line of the other.

![The first line of Der Leiermann with its words at 7.5 points, in the SemiBold and in the ExtraBold, and below it two lines of the poem in both, at 9.4, 7.8, 6.2 and 4.7 points](img/very-small.png)

[`Old-Standard-showcase.pdf`](Old-Standard-showcase.pdf) shows the whole family on eight pages, to look at or to print. Print it at 100 per cent to see the words at the sizes it gives.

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

The four new styles are at version 1.1, made from Old Standard 2.7. [`FONTLOG.txt`](FONTLOG.txt) says what each version brings. A release never changes once it's out, so a score or a book can always be opened again with the version it was set in.

Old Standard itself is maintained by Robert Alessi and Antonis Tsolomitis and published [on CTAN](https://ctan.org/pkg/oldstandard), and that's where to look for new versions of its own four styles. The four new ones aren't part of that package, so any faults in them are mine, not theirs.

## How it came about

In December 2026 I was looking for a text font for [Ooloi](https://www.ooloi.org), the music notation software I'm writing. Times is so common that nobody sees it any more. Working on Ooloi had made it clear to me that every good music font is an artistic statement in itself, and I wanted a serif that belongs with them, one that could have stood in a score by Strauss or Schönberg. The search led to Old Standard, which I [wrote about on the Ooloi blog](https://www.ooloi.org/home/old-standard). It's contemporary with many of the plates I take as models, it has Greek and Cyrillic as well as Latin, and it's free.

It's also light. Roland Gurt, who knows the old plates, pointed out that a font's regular weight is mostly thinner than what suits a well-balanced page of music, and that a medium or a semibold may do better. A few days later came another pointer from Roland, to Old Music Standard.

Đuro Živković made Old Music Standard and [shared it on NOTATIO](https://notat.io/viewtopic.php?t=786), the forum for music notation, in 2021. It's Old Standard with heavier strokes, for expression marks and the other words of a score, and with the italic f redrawn to look like the forte of the music. He had seen what Old Standard needed to be usable for music, and the engravers on the forum took to it at once.

In typographical terms, what he had made was a SemiBold. That gave me the idea of doing it properly, as a complete family: a SemiBold and an ExtraBold, each with an italic, named as Old Standard's own styles are and with every character they have. The new styles are made afresh from Old Standard and nothing is copied from Old Music Standard's files, but the idea of a heavier Old Standard for music, with an f to match, is his.

None of this changes Old Music Standard. Scores and parts have been published with it, and they should look the same the next time they're opened. The new styles have names of their own, so both can be installed side by side.

I've decided to bundle the whole family with [Ooloi](https://www.ooloi.org) and to make it the default font for text there; how Ooloi works is described in [its documentation](https://github.com/PeterBengtson/Ooloi-docs). So what Đuro began in 2021 is the basis of how words look in Ooloi. The family has a home of its own here because it's useful outside Ooloi too, and not only for music.

Peter Bengtson

## Installing and choosing the styles

Download the fonts from the [latest release](https://github.com/PeterBengtson/Old-Standard-font-family/releases/latest), unpack the file, and install the eight `.otf` files as you would any other fonts. Some programs then show all of them under Old Standard. Those that only know four styles to a family should show three families: Old Standard, Old Standard SemiBold and Old Standard ExtraBold.

The bold that goes with the SemiBold is the ExtraBold. Choose it by name: a program's button for bold doesn't lead to it from the SemiBold.

If you already have Old Standard installed, you only need the four new files. Google Fonts' [Old Standard TT](https://fonts.google.com/specimen/Old+Standard+TT) is another build, with a family name of its own, so it doesn't join these.

## How the new styles were made

They're computed from Old Standard's own outlines, so that every character is treated alike, from A to the rarest Greek letter. Making strokes thicker is the easy part. Most of the work has been in matching the weight Đuro chose, and in keeping everything around the strokes as it should be.

**The weight.** Đuro's letters were measured and compared with Old Standard's: the stem of the l, the thick and the thin strokes of the o, the bar of the H and the width of the n. The strokes were then thickened by the amount that brings the stems to the same weight, which is 26 thousandths of the em in the SemiBold and 30 in its italic. In thousandths of the em:

| | Stem of l | Thick of o | Thin of o | Bar of H | Width of n |
| --- | --- | --- | --- | --- | --- |
| Old Standard Regular | 72.0 | 88 | 24 | 32 | 540 |
| Old Music Standard Regular | 98.0 | 113 | 51 | 63 | 564 |
| **SemiBold** | 98.0 | 114 | 48 | 55 | 566 |
| Old Standard Italic | 66.9 | 72 | 24 | 32 | 572 |
| Old Music Standard Italic | 98.1 | 102 | 55 | 46 | 604 |
| **SemiBold Italic** | 98.5 | 102 | 51 | 58 | 602 |

The ExtraBold is Old Standard's Bold made 26 thousandths heavier, and the ExtraBold Italic its Bold Italic made 20 heavier.

**The heights.** A stroke that grows on all sides makes the whole letter taller. That is taken back, so the baseline, the x-height, the capitals and the descenders are where they were.

**The space between the letters.** Each letter gets as much more room as its strokes have gained, so the white between the letters is Old Standard's own. In the ExtraBold and its italic the letters stand closer, by half of that gain. Letters that would then touch, such as f and h in *aufhören*, are kerned back to the distance they have in Old Standard, in Greek and Cyrillic as well as in Latin.

**The accents and the dots.** When both a letter and its accent grow, the white between them shrinks, and small accents soon run into their letters. So in more than 700 accented letters of each style the accents are moved away again, upwards above the letter and downwards below it, and one upon the other where there are two, until the white is what it was. This goes for the dots of ä, ö and ü as for any other accent. The points where programs attach separate accents move with them. The dots of i and j stay at their height.

**The italic f.** It's drawn after the forte of Steinberg's [Bravura](https://github.com/steinbergmedia/bravura), with its stem thinned to suit the letters around it. Its distance to the other letters was measured and corrected pair by pair, more than 1,300 pairs in the SemiBold Italic and 1,500 in the ExtraBold Italic. Two or more f's in a row share one bar, however many they are. An i or a j after an f has no dot, since the ball of the f ends where the dot would be, and *fi* could be read as *fï*. In Turkish, where the dot tells two letters apart, it stays.

![The new italic f, one to six in a row with one bar running through them, and in the words affettuoso, offertorio, sforzando, soffocato and fine](img/italic-f.png)

**The flat, the natural and the sharp.** Old Standard has no ♭, ♮ or ♯, and a clarinet in B♭ needs one. Those of ten fonts were set beside the SemiBold, and Bravura's suit it best: their heavy strokes are nearly as thick as the letters'. They're made a little taller than the capitals, thickened to match each style, and kerned like the letters. In the italics they stand upright, as they do on the stave.

![Clarinet in B♭, F♮ and C♯ minor in the four new styles](img/accidentals.png)

**Where two strokes stand close.** A stroke that grows takes its room from the white beside it, and in a narrow place two strokes grow into the same white. The ball of the ß then touches its stem, and the two bars of the $ run together. So each edge grows by an amount of its own, in full where there's room, and less where it faces another edge closely. The shorter edge gives way, so that a long, straight stem stays straight, and a straight edge gives the same from end to end. Corners fill a little, as they do in any heavier letter.

**Characters in several pieces.** The exclamation mark has its dot, the ő its two strokes, and quotation marks come in pairs. Each piece keeps its shape, and the pieces are moved apart until the white between them shows again. The two dots of a dieresis move together and stay level. Where moving pieces apart makes the character wider, its width in the line grows with it.

**Small characters.** Raised and lowered letters and figures, and the figures of fractions, are so small that the full growth would fill them. They get 60 per cent of it. What stands inside a ring, such as the R of ®, also grows less than the ring around it, and is made a little smaller where it would still be too close.

**The curves.** Thickening leaves an outline of many short pieces, which looks slightly angular when it's enlarged. So every curve is drawn again with a few long ones, always within 3 thousandths of the em of the computed line. Straight lines and corners stay where they are.

**Hints.** On a screen with few pixels to a letter, one stem can come out two pixels wide and the next one three. Hints tell the computer where the stems are, so that they come out alike. They're made from the finished outlines with Adobe's font tools, and the outlines stay as they are.

**Old Standard's own faults.** Going through every character has turned up a few faults in Old Standard's files. Some characters have a width that doesn't suit them, such as the Roman numerals of the Bold Italic, so that they're printed over what follows. And in text marked as German, Polish or Dutch some features are missing, small capitals among them. These are put right in the new styles, and [`FONTLOG.txt`](FONTLOG.txt) lists them. Old Standard's own four styles are here as they were published.

**Every character checked.** Each character is compared with Old Standard's own by measurement: whether strokes have met or a white has closed, and whether the narrowest white has become too narrow. Then all of them have been looked at, each beside Old Standard's own.

Each new style has every character and every typographic feature of the style it's made from, small capitals among them.

![Names and sentences in Czech, Polish, French, Icelandic, Serbian, Swedish, Russian and ancient Greek](img/languages.png)

## Licence

The fonts are under the [SIL Open Font License](https://openfontlicense.org) 1.1. You may use them for anything, print with them, embed them in documents, change them and pass them on, but not sell them by themselves. [`OFL.txt`](OFL.txt) has the licence and the copyright notices, and has to go with the fonts wherever they go. [`FONTLOG.txt`](FONTLOG.txt) has the history of Old Standard, with the new styles at the top.

## Credits

- **Alexey Kryukov** designed [Old Standard](https://ctan.org/pkg/oldstandard).
- **Robert Alessi** and **Antonis Tsolomitis** have revised and extended it since, and maintain it.
- **Đuro Živković** made [Old Music Standard](https://notat.io/viewtopic.php?t=786), the inspiration for the new styles.
- **Roland Gurt** saw that text in music needs more weight, and pointed the way to Old Music Standard.
- **Steinberg Media Technologies** made [Bravura](https://github.com/steinbergmedia/bravura), which the new italic f, the flat, the natural and the sharp come from.
- **Peter Bengtson** made the four new styles, for [Ooloi](https://www.ooloi.org).
