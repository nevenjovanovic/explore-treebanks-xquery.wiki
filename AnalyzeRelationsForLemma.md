# Analyze relations for a given lemma

*The task:* we want to analyze annotated syntactic relations of lemmata such as γάρ or γε over Vanessa Gorman's XML collection of sentences.

*Materials and procedure:* Gorman's collection is transformed into the `grc-tb-g` XML database (see the section ["Create databases" on the wiki home page](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki). Then we can run the following XQuery scripts:

1. [analyzeSpecificLemmaRelation.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/analyzeSpecificLemmaRelation.xq) to retrieve a breakdown of relations for an individual lemma with count of occurrences for each relation
2. [analyzeSpecificLemmaRelationIndex.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/analyzeSpecificLemmaRelationIndex.xq) to retrieve unusual cases, relations which diverge from the norm, and names of documents in which they appear


## Sample results for γάρ and γε

Produced by the script [analyzeSpecificLemmaRelation.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/analyzeSpecificLemmaRelation.xq).

**Some observations** γάρ is usually annotated as `AuxY` relation (sentence adverbial); all other cases should be inspected.

γε is usually annotated as `AuxZ` relation (emphasizing particle).


# Statistics on Vanessa Gorman's Greek treebank collection: relations of lemma γάρ, 2020-04-11+02:00

Script name: analyzeSpecificLemmaRelation.xq

Relation | Count
---- | ----
(none given) | 1
ADV | 3
ATR | 10
AuxP | 3
AuxR | 2
AuxY | 4112
AuxY_CO | 1
AuxZ | 12
SBJ | 1

# Statistics on Vanessa Gorman's Greek treebank collection: relations of lemma γε, 2020-04-11+02:00

Script name: analyzeSpecificLemmaRelation.xq

Relation | Count
---- | ----
ADV | 1
ATR | 2
AuxX | 1
AuxY | 29
AuxZ | 787

# Analysis of Vanessa Gorman's Greek treebank collection: relations of the lemma γάρ with less than 100 occurrences, 2020-04-11+02:00

Script name: analyzeSpecificLemmaRelationIndex.xq

Relation | Count | Documents
---- | ---- | ---- 
(none given) | 1 | polybius 10_1-10 bu1.xml
ADV | 3 | xen hell 3 bu1.xml; Antiphon 5 bu2.xml; plato apology.xml
ATR | 10 | demosthenes 18 101-150 bu2.xml; Plut Alcib 1-17 bu1.xml; thuc 1 81-100 bu2.xml; antiphon 2 bu2.xml; Polybius 21_1-10 bu1.xml; xen cyr 8.8 bu1.xml; polybius 2_11-20 bu1.xml; plato apology.xml; plato apology.xml; plato apology.xml
AuxP | 3 | antiphon 2 bu2.xml; thuc 1 21-40 bu4.xml; Aristotle Politics book 2 bu2.xml
AuxR | 2 | plutarch lycurgus 16-31 bu2.xml; hdt 1 60-79 bu2 2019.xml
AuxY_CO | 1 | demosthenes 18 201-275 bu1.xml
AuxZ | 12 | Lysias 12 bu1.xml; athen13 90-95 2019.xml; Aristotle Politics book 1 bu1.xml; Aeschines 1 51-100 bu1.xml; Aeschines 1 51-100 bu1.xml; Antiphon 5 bu2.xml; Antiphon 5 bu2.xml; Antiphon 5 bu2.xml; Antiphon 5 bu2.xml; athen13 90-95 jan 15.xml; Appian BC 1.11-14 bu1.xml; antiphon 6 bu2.xml
SBJ | 1 | antiphon 2 bu2.xml
# Analysis of Vanessa Gorman's Greek treebank collection: relations of the lemma γε with less than 100 occurrences, 2020-04-11+02:00

Script name: analyzeSpecificLemmaRelationIndex.xq

Relation | Count | Documents
---- | ---- | ---- 
ADV | 1 | Antiphon 5 bu2.xml
ATR | 2 | Appian BC 1.11-14 bu1.xml; antiphon 6 bu2.xml
AuxX | 1 | demosthenes 18 1-50 bu2.xml
AuxY | 29 | dion hal 1.76-90 bu1.xml; polybius 9_34-45 bu1.xml; athen12 40-49 2019.xml; athen12 40-49 2019.xml; athen13 10-19 jan 15.xml; athen13 10-19 jan 15.xml; Plut Alcib 1-17 bu1.xml; plutarch lycurgus 1-15 bu4.xml; athen12 70-81 jan 15.xml; athen13 1-9 2019.xml; athen13 1-9 2019.xml; athen13 1-9 2019.xml; Polybius 21_31-47 bu1.xml; athen13 20-29 jan 15.xml; hdt 1 1-19 bu3 2019.xml; athen13 20-29 2019.xml; athen12 1-9 2019.xml; athen13 10-19 2019.xml; athen13 10-19 2019.xml; hdt 1 100-119 bu3 2019.xml; hdt 1 100-119 bu3 2019.xml; Antiphon 5 bu2.xml; athen12 40-49 jan 15.xml; athen12 40-49 jan 15.xml; athen13 1-9 jan 15.xml; athen13 1-9 jan 15.xml; athen13 1-9 jan 15.xml; xen hell 2 bu1.xml; athen12 70-81 2019.xml
