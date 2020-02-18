# Visualize a dependency tree fragment: a prototype

The working hypothesis is that we can understand a Greek sentence easier if we can see which word is dependent on, and which word is governed by, a word in the sentence.

Here is a prototype of such dependency tree fragments in a reading environment (with tooltips showing lemmata):

* [Xenophon, Hellenica 1, 1-4](http://croala.ffzg.unizg.hr/grcfrag/xen-hell-1-1-4.html)
* [Josephus Flavius, Bellum Judaicum 1, 11-15](http://croala.ffzg.unizg.hr/grcfrag/josephus-BJ-1-11-15.html)
* [Aeschines 1, 51-100](http://croala.ffzg.unizg.hr/grcfrag/aeschines1-51-100.html)
* [Aristoteles Politica, 2](http://croala.ffzg.unizg.hr/grcfrag/arist-pol-2.html)

Here, as elsewhere, we have used the [treebank collection of Vanessa Gorman](https://zenodo.org/record/3596076). The texts were made available by the Perseus Digital Library.

The ALDT XML was transformed by XQuery script [transformALDTtoHTMLwithHighlight.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/transformALDTtoHTMLwithHighlight.xq). Some jQuery was used for (very simple) highlighting functions. Lemmata are shown by the [PowerTip jQuery plugin](https://stevenbenner.github.io/jquery-powertip/). The presentation was inspired by [Christopher Blackwell's work](http://folio2.furman.edu/readingKit/).
