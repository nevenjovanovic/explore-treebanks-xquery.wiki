# Explore (Greek) treebanks with XQuery: descriptions of queries and the database

The XML database uses linguistic annotations from [Vanessa Gorman's](https://history.unl.edu/vanessa-b-gorman) Greek treebank collection [Github repository](https://github.com/vgorman1/Greek-Dependency-Trees/tree/master/xml%20versions).

## Create databases

XQueries: 
1. [createGrcTBG.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/createGrcTBG.xq) -- create from local cloned repository of Vanessa Gorman's treebanks
2. [createGrcTBGpull.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/createGrcTBGpull.xq) and [populateGrcTBGfromGit.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/populateGrcTBGfromGit.xq) -- pull treebank files directly from Vanessa Gorman's Github repository
3. Other: [a list of XQuery scripts](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki/XQueryScriptsList) for treebank analysis, on the example of Vanessa Gorman's collection

# Statistics on Vanessa Gorman's Greek treebank collection, 2019-10-12+02:00

As produced by [GrcTBStatsGeneral.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/GrcTBStatsGeneral.xq).


Texts (documents): 132

Sentences: 22308

Words: 535581

Words excluding punctuation marks: 478574

Ellipses (words originally omitted, added for analysis): 7133

Words with missing or undefined annotations: 8800

## Sentences (S) grouped by word count (W), in descending order

See the table on [separate wiki page](SentencesByWordcount)

# Statistics on syntactic relations

See results on a separate [page](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki/StatsRelations)

# Statistics on parts of speech (POS)

See results on a separate [page](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki/StatsPOS)

# Statistics on individual relations

Which POS take on a role of a specific relation?

XQuery script:  [FindPOStag.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/FindPOStag.xq).

See the report for AuxZ, emphasizing particle:[POStagAuxZ](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki/POStagAuxZ).

# Count of wordforms, first 200 wordforms with frequency count

XQuery script: [FindWordforms1.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/FindWordforms1.xq)

Report: [WordformsList](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki/WordformsList) (66,313 wordforms on 2019-10-16)

# Lemmata by occurrence count

How many lemmata, how many occurrences of each one?

XQuery script: [FindLemmata.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki/FindLemmata.xq)

The report: [LemmataList](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki/LemmataList) (18,056 lemmata on 2019-10-16)

# Statistics on syntactic trees

Alpheios ALDT XML transformed into nested trees as proposed by [Bozia 2018](https://nbn-resolving.org/urn:nbn:de:bsz:15-qucosa2-319358), for easier retrieving of children and parent nodes, using script [ListToTree.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/ListToTree.xq) to populate a new database, created by [createGrcTBGTree.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/createGrcTBGTree.xq). Only sentences with existing `@head` attribute values are included.

Database: `grc-tb-g-tree`

Date: 2019-10-18+02:00

Documents: 123

Sentences: 20,830

Words: 500,098

See the analysis on a [separate page](StatisticsTrees).

# Presenting the dependency tree fragment: a prototype

The working hypothesis is that we can understand a Greek sentence easier if we can see which word is dependent on, and which word is governed by, a word in the sentence.

Here is a prototype of such dependency tree fragments in a reading environment (with tooltips showing lemmata):

* [Xenophon, Hellenica 1, 1-4](http://croala.ffzg.unizg.hr/grcfrag/xen-hell-1-1-4.html)
* [Josephus Flavius, Bellum Judaicum 1, 11-15](http://croala.ffzg.unizg.hr/grcfrag/josephus-BJ-1-11-15.html)
* [Aeschines 1, 51-100](http://croala.ffzg.unizg.hr/grcfrag/aeschines1-51-100.html)
* [Aristoteles Politica, 2](http://croala.ffzg.unizg.hr/grcfrag/arist-pol-2.html)

Here, as elsewhere, we have used the [treebank collection of Vanessa Gorman](https://zenodo.org/record/3596076). The texts were made available by the Perseus Digital Library.

The ALDT XML was transformed by XQuery script [transformALDTtoHTMLwithHighlight.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/transformALDTtoHTMLwithHighlight.xq). Some jQuery was used for (very simple) highlighting functions. Lemmata are shown by the [PowerTip jQuery plugin](https://stevenbenner.github.io/jquery-powertip/). The presentation was inspired by [Christopher Blackwell's work](http://folio2.furman.edu/readingKit/).

# A note on composed and decomposed characters in Greek Unicode

A brief explanation on [difference between Unicode NFC and NFD sequences, and how to work with that in XQuery](UnicodeNFC).

