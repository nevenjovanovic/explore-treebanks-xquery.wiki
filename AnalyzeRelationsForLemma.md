# Analyze relations for a given lemma

*The task:* we want to analyze annotated syntactic relations of lemmata such as γάρ or γε over Vanessa Gorman's XML collection of sentences.

*Materials and procedure:* Gorman's collection is transformed into the `grc-tb-g` XML database (see the section ["Create databases" on the wiki home page](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki). Then we run the following XQuery script:

1. [analyzeSpecificLemmaRelation.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/analyzeSpecificLemmaRelation.xq) to retrieve a breakdown of relations for an individual lemma with count of occurrences for each relation
2. `TBA` to retrieve locations of unusual cases, relations which diverge from the norm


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
