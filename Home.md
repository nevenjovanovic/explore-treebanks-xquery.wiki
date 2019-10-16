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

S | W
 ---- | ---- 
1 | 208
1 | 194
1 | 184
1 | 173
1 | 155
1 | 151
1 | 150
1 | 147
1 | 146
1 | 145
1 | 144
2 | 143
1 | 137
1 | 136
1 | 135
1 | 134
1 | 131
3 | 130
1 | 129
2 | 128
1 | 127
3 | 125
3 | 124
2 | 123
3 | 122
3 | 120
1 | 119
3 | 118
1 | 116
2 | 115
2 | 114
2 | 113
2 | 112
3 | 111
6 | 110
3 | 109
2 | 108
2 | 107
2 | 106
5 | 105
2 | 104
5 | 103
3 | 102
2 | 101
2 | 100
5 | 99
4 | 98
6 | 97
3 | 96
3 | 95
6 | 94
8 | 93
12 | 92
7 | 91
6 | 90
21 | 89
11 | 88
17 | 87
9 | 86
10 | 85
11 | 84
11 | 83
13 | 82
9 | 81
15 | 80
13 | 79
17 | 78
27 | 77
12 | 76
11 | 75
18 | 74
12 | 73
25 | 72
31 | 71
15 | 70
20 | 69
27 | 68
25 | 67
37 | 66
37 | 65
33 | 64
43 | 63
45 | 62
48 | 61
52 | 60
49 | 59
48 | 58
59 | 57
58 | 56
85 | 55
76 | 54
78 | 53
88 | 52
92 | 51
102 | 50
108 | 49
122 | 48
129 | 47
141 | 46
134 | 45
134 | 44
154 | 43
177 | 42
223 | 41
200 | 40
191 | 39
218 | 38
236 | 37
262 | 36
257 | 35
288 | 34
322 | 33
334 | 32
387 | 31
385 | 30
406 | 29
467 | 28
484 | 27
522 | 26
564 | 25
583 | 24
631 | 23
615 | 22
670 | 21
665 | 20
737 | 19
782 | 18
776 | 17
802 | 16
794 | 15
812 | 14
787 | 13
774 | 12
707 | 11
738 | 10
677 | 9
611 | 8
542 | 7
467 | 6
326 | 5
241 | 4
78 | 3
81 | 2
8 | 1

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

# A note on composed and decomposed characters in Greek Unicode

A brief explanation on [difference between Unicode NFC and NFD sequences, and how to work with that in XQuery](UnicodeNFC).

