# Unicode precomposing and decomposing characters in Greek

There are two approaches to representing accented characters on a computer. A glyph can include everything at once, or it can actually be a composition of a letter glyph and all required accent (and other diacritic) glyphs.

This is important for Greek, where a letter (mostly representing a vowel or semivowel) can have not only accents, but also breathings or iota subscribed.

So, what is written as έ is actually a combination of GREEK SMALL LETTER EPSILON + COMBINING ACUTE ACCENT stress mark, Greek oxia, tonos – or it can actually be έ GREEK SMALL LETTER EPSILON WITH TONOS. In analyzes (comparing, counting etc.) the two epsilons are not equal. The shorter, fully composed form follows the NFC standard, while the long, fully decomposed form is called NFD.

More about that: [Unicode Normalization](https://www.win.tue.nl/~aeb/linux/uc/nfc_vs_nfd.html).

How do we tell the computer that NFC = NFD, that different characters should be treated as equal?

In XQuery 3.1, luckily, there is a function for that: [fn:normalize-unicode](https://www.w3.org/TR/xpath-functions-31/#func-normalize-unicode).  In this repository, it is applied in the script [FindLemmata.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/FindLemmata.xq).

The NFC/NFD variability should definitely be taken into account when analyzing lemmata and wordforms in treebanks (and, actually, everywhere else when we computationally manipulate Greek), or we will not be getting valid results.

