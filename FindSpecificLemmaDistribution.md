# Find a specific lemma, analyze its distribution

*The task:* we want to analyze distribution of lemmata such as γάρ or γε over Vanessa Gorman's XML collection of annotated sentences.

*Materials and procedure:* Gorman's collection is transformed into the `grc-tb-g` XML database (see the section ["Create database" on the wiki home page](https://github.com/nevenjovanovic/explore-treebanks-xquery/wiki). Then we run some of the following XQuery scripts:

1. [FindLemmaIndividual.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/FindLemmaIndividual.xq) to retrieve all occurrences of an individual lemma with names of documents in which it occurs
2. [FindLemmataSpecific.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/FindLemmataSpecific.xq) to simply return all occurrences of a lemma, with a textual header reporting basic information about the database and date
3. [FindLemmataSpecificDistribution.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/FindLemmataSpecificDistribution.xq) to report counts of occurrences of the lemma by document, with the ratio of this count to the total word count (count of occurrences / total count of occurrences), rounded to three decimal places

## Sample results for γάρ and γε

Produced by the script [FindLemmataSpecificDistribution.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/FindLemmataSpecificDistribution.xq).

**NB** Of 153 documents in the database, there are 153 documents with γάρ, 140 documents with γε

**Some observations** There are documents in which γε does not appear at all.

The span of relative frequency for γάρ is 1.92-0.12, for γε it is 0.57-0.01.

# Statistics on Vanessa Gorman's Greek treebank collection: lemma γάρ, 2020-04-09+02:00

Script name: FindLemmataSpecificDistribution.xq

Document | lemma count | lemma count to total words ratio
----- | ------- | ----------
antiphon 2 bu2.xml | 56 | 1.921
Aristotle Politics book 1 bu1.xml | 143 | 1.862
Aristotle Politics book 2 bu2.xml | 204 | 1.674
Antiphon 5 bu2.xml | 98 | 1.314
plato apology.xml | 125 | 1.195
Lysias 1 bu1.xml | 31 | 1.094
hdt 1 1-19 bu3 2019.xml | 28 | 1.091
thuc 1 1-20 bu5.xml | 37 | 1.083
lysias 19 bu1.xml | 39 | 1.076
xen cyr 8.8 bu1.xml | 16 | 1.028
antiphon 1 bu2.xml | 21 | 1.026
polybius 9_21-33 bu1.xml | 35 | 0.976
Aeschines 1 151-196 bu1.xml | 36 | 0.967
josephus BJ 1.21-25 bu1.xml | 55 | 0.963
thuc 1 81-100 bu2.xml | 30 | 0.946
athen13 90-95 2019.xml | 14 | 0.942
athen13 90-95 jan 15.xml | 14 | 0.942
athen13 1-9 jan 15.xml | 20 | 0.913
Demosthenes 1 bu1.xml | 20 | 0.912
athen13 1-9 2019.xml | 20 | 0.91
lysias 13 bu1.xml | 50 | 0.886
Polybius 21_11-20 bu1.xml | 24 | 0.884
Lysias 12 bu1.xml | 49 | 0.869
polybius 6 2-15 bu1.xml | 44 | 0.863
polybius 6 46-58 bu1.xml | 32 | 0.861
Demosthenes 4 Phil1 bu1.xml | 34 | 0.861
thuc 1 121-146 bu3.xml | 46 | 0.853
Aeschines 1 51-100 bu1.xml | 33 | 0.848
hdt 1 190-216 bu2 2019.xml | 36 | 0.838
hdt 1 120-149 bu2 2019.xml | 35 | 0.825
polybius 10_1-10 bu1.xml | 24 | 0.824
polybius 10_21-35 bu2.xml | 35 | 0.824
hdt 1 20-39 bu2 2019.xml | 25 | 0.823
antiphon 6 bu2.xml | 33 | 0.822
athen12 1-9 2019.xml | 18 | 0.818
demosthenes 18 1-50 bu2.xml | 34 | 0.815
Aeschines 1 1-50 bu1.xml | 35 | 0.802
Aeschines 1 101-150 bu1.xml | 32 | 0.801
hdt 1 150-169 bu3 2019.xml | 20 | 0.796
athen12 60-69 jan 15.xml | 22 | 0.787
athen12 60-69 2019.xml | 22 | 0.787
thuc 1 61-80 bu3.xml | 30 | 0.786
polybius 9_1-20 bu1.xml | 43 | 0.782
athen13 10-19 jan 15.xml | 19 | 0.776
hdt 1 40-59 bu2 2019.xml | 19 | 0.775
athen13 40-49 2019.xml | 26 | 0.773
athen13 40-49 jan 15.xml | 26 | 0.773
demosthenes 18 201-275 bu1.xml | 44 | 0.773
athen13 10-19 2019.xml | 19 | 0.768
xen cyr 1_6 bu1.xml | 38 | 0.766
plutarch lycurgus 16-31 bu2.xml | 41 | 0.763
ps xen ath pol bu1.xml | 28 | 0.752
ps xen ath pol bu2.xml | 28 | 0.752
xen cyr 1_5 bu1.xml | 9 | 0.737
thuc 3.1-20 bu1.xml | 22 | 0.733
Polybius 21_21-30 bu1.xml | 27 | 0.731
josephus BJ 1.3-5 bu2.xml | 17 | 0.729
thuc 1 41-60 bu3.xml | 20 | 0.727
demosthenes 18 101-150 bu2.xml | 31 | 0.719
hdt 1 60-79 bu2 2019.xml | 26 | 0.719
plutarch lycurgus 1-15 bu4.xml | 38 | 0.712
athen13 20-29 jan 15.xml | 19 | 0.71
polybius 9_34-45 bu1.xml | 18 | 0.708
athen13 20-29 2019.xml | 19 | 0.708
plutarch alex fort aut virt bu2.xml | 69 | 0.702
diodsic 11_81-92 bu1.xml | 21 | 0.701
xen cyr 8.1-8.4 bu1.xml | 68 | 0.694
polybius1 1-9 2017.xml | 18 | 0.694
Plut Alcib 18-39 bu1.xml | 48 | 0.686
demosthenes 18 276-324 bu1.xml | 26 | 0.665
dion hal 1.16-30 bu1.xml | 31 | 0.664
josephus BJ 1.16-20 bu1.xml | 32 | 0.663
josephus BJ 1.11-15 bu1.xml | 27 | 0.655
dion hal 1.1-15 bu2.xml | 30 | 0.651
xen cyr 1_3-4 bu1.xml | 36 | 0.651
athen13 80-89 jan 15.xml | 20 | 0.648
athen13 80-89 2019.xml | 20 | 0.648
Lysias 14 bu1.xml | 18 | 0.643
diodsic 11_1-20 bu4.xml | 40 | 0.64
demosthenes 49 tree.xml | 32 | 0.639
polybius1 60-69 2017.xml | 20 | 0.639
athen12 10-19 2019.xml | 18 | 0.636
xen cyr 8_5-7 bu1.xml | 31 | 0.634
demosthenes 18 151-200 bu2.xml | 27 | 0.629
polybius 10_36-49 bu1.xml | 28 | 0.624
polybius1 10-19 2017.xml | 21 | 0.621
diodsic11_21-40 bu2.xml | 36 | 0.619
polybius 2_31-40 bu2.xml | 19 | 0.617
Plut Alcib 1-17 bu1.xml | 27 | 0.607
thuc 3.21-40 bu1.xml | 24 | 0.607
polybius 2_41-50 bu1.xml | 16 | 0.588
hdt 1 170-189 bu2 2019.xml | 19 | 0.577
polybius 2_51-60 bu1.xml | 17 | 0.574
plut fortuna romanorum bu1.xml | 30 | 0.573
polybius 6 31-45 bu1.xml | 26 | 0.567
demosthenes 18 51-100 bu1.xml | 23 | 0.566
polybius1 50-59 2017.xml | 17 | 0.561
athen13 50-59 2019.xml | 14 | 0.559
athen13 50-59 jan 15.xml | 14 | 0.559
Lysias 23 bu1.xml | 5 | 0.558
hdt 1 80-99 bu5 2019.xml | 22 | 0.553
athen12 40-49 jan 15.xml | 13 | 0.549
athen12 40-49 2019.xml | 13 | 0.546
athen12 70-81 2019.xml | 17 | 0.541
hdt 1 100-119 bu3 2019.xml | 17 | 0.539
athen12 70-81 jan 15.xml | 17 | 0.538
thuc 1 21-40 bu4.xml | 20 | 0.533
polybius 10_11-20 bu1.xml | 18 | 0.529
thuc 1 101-120 bu2.xml | 16 | 0.518
polybius1 80-88 2017.xml | 14 | 0.516
xen cyr 1_1-2 bu1.xml | 13 | 0.512
polybius 2_61-71 bu2.xml | 16 | 0.511
Polybius 21_1-10 bu1.xml | 9 | 0.49
polybius 6 16-30 bu1.xml | 19 | 0.487
Dem 59 Neaira 2019.xml | 51 | 0.486
diodsic11_41-60 bu1.xml | 25 | 0.484
polybius1 30-39 2017.xml | 15 | 0.467
demosthenes 46 tree.xml | 10 | 0.461
josephus BJ 1.1-2 bu1.xml | 15 | 0.451
athen12 20-29 jan 15.xml | 9 | 0.447
athen12 20-29 2019.xml | 9 | 0.444
xen hell 2 bu1.xml | 39 | 0.432
athen13 70-79 2019.xml | 11 | 0.423
athen13 70-79 jan 15.xml | 11 | 0.423
josephus BJ 1.6-10 bu1.xml | 19 | 0.407
Polybius 21_31-47 bu1.xml | 16 | 0.399
polybius1 20-29 2017.xml | 15 | 0.398
polybius 2_11-20 bu1.xml | 13 | 0.39
polybius 2_21-30 bu2.xml | 12 | 0.388
polybius 2_1-10 bu1.xml | 11 | 0.388
dion hal 1.76-90 bu1.xml | 23 | 0.379
polybius1 70-79 2017.xml | 11 | 0.364
athen12 30-39 jan 15.xml | 7 | 0.359
athen12 30-39 2019.xml | 7 | 0.359
athen13 30-39 2019.xml | 9 | 0.357
athen13 30-39 jan 15.xml | 9 | 0.357
Appian BC 1.11-14 bu1.xml | 22 | 0.357
xen hell 3 bu1.xml | 34 | 0.346
dion hal 1.61-75 bu1.xml | 17 | 0.343
athen12 50-59 jan 15.xml | 10 | 0.334
athen12 50-59 2019.xml | 10 | 0.333
diodsic11_61-80 bu1.xml | 18 | 0.33
dion hal 1.31-45 bu1.xml | 15 | 0.316
lysias 15.xml | 2 | 0.291
athen13 60-69 2019.xml | 7 | 0.29
athen13 60-69 jan 15.xml | 7 | 0.289
Appian BC 1.8-10 bu1.xml | 17 | 0.257
dion hal 1.46-60 bu1.xml | 13 | 0.247
polybius1 40-49 2017.xml | 8 | 0.232
Appian BC 1.5-7 bu1.xml | 12 | 0.205
Appian BC 1.0-1.4 bu1.xml | 14 | 0.199
xen hell 1_5-7 bu1.xml | 8 | 0.181
xen hell 1_1-4 bu2.xml | 5 | 0.121

# Statistics on Vanessa Gorman's Greek treebank collection: lemma γε, 2020-04-09+02:00

Script name: FindLemmataSpecificDistribution.xq

Document | lemma count | lemma count to total words ratio
----- | ------- | ----------
xen cyr 8.8 bu1.xml | 9 | 0.578
xen cyr 1_6 bu1.xml | 23 | 0.463
Antiphon 5 bu2.xml | 32 | 0.429
plato apology.xml | 43 | 0.411
antiphon 1 bu2.xml | 8 | 0.391
josephus BJ 1.1-2 bu1.xml | 13 | 0.391
athen13 1-9 jan 15.xml | 8 | 0.365
athen13 1-9 2019.xml | 8 | 0.364
demosthenes 18 201-275 bu1.xml | 19 | 0.334
xen cyr 1_5 bu1.xml | 4 | 0.328
polybius 9_34-45 bu1.xml | 8 | 0.315
polybius 9_21-33 bu1.xml | 11 | 0.307
demosthenes 18 101-150 bu2.xml | 13 | 0.302
athen13 40-49 2019.xml | 10 | 0.297
athen13 40-49 jan 15.xml | 10 | 0.297
thuc 1 61-80 bu3.xml | 11 | 0.288
xen cyr 1_3-4 bu1.xml | 15 | 0.271
polybius 6 46-58 bu1.xml | 10 | 0.269
josephus BJ 1.21-25 bu1.xml | 15 | 0.263
hdt 1 120-149 bu2 2019.xml | 11 | 0.259
demosthenes 18 276-324 bu1.xml | 10 | 0.256
xen cyr 8.1-8.4 bu1.xml | 25 | 0.255
polybius 2_11-20 bu1.xml | 8 | 0.24
polybius 2_51-60 bu1.xml | 7 | 0.236
Aeschines 1 51-100 bu1.xml | 9 | 0.231
josephus BJ 1.16-20 bu1.xml | 11 | 0.228
athen12 1-9 2019.xml | 5 | 0.227
Aristotle Politics book 2 bu2.xml | 26 | 0.213
Aeschines 1 1-50 bu1.xml | 9 | 0.206
athen13 90-95 2019.xml | 3 | 0.202
athen13 90-95 jan 15.xml | 3 | 0.202
athen13 50-59 2019.xml | 5 | 0.2
athen13 50-59 jan 15.xml | 5 | 0.2
xen hell 2 bu1.xml | 18 | 0.199
lysias 13 bu1.xml | 11 | 0.195
lysias 19 bu1.xml | 7 | 0.193
demosthenes 18 1-50 bu2.xml | 8 | 0.192
plut fortuna romanorum bu1.xml | 10 | 0.191
athen13 20-29 jan 15.xml | 5 | 0.187
athen13 20-29 2019.xml | 5 | 0.186
demosthenes 18 151-200 bu2.xml | 8 | 0.186
Demosthenes 1 bu1.xml | 4 | 0.182
athen12 10-19 2019.xml | 5 | 0.177
xen hell 3 bu1.xml | 17 | 0.173
antiphon 2 bu2.xml | 5 | 0.172
josephus BJ 1.3-5 bu2.xml | 4 | 0.172
athen12 40-49 jan 15.xml | 4 | 0.169
plutarch lycurgus 16-31 bu2.xml | 9 | 0.168
athen12 40-49 2019.xml | 4 | 0.168
polybius 2_61-71 bu2.xml | 5 | 0.16
demosthenes 49 tree.xml | 8 | 0.16
hdt 1 100-119 bu3 2019.xml | 5 | 0.159
hdt 1 150-169 bu3 2019.xml | 4 | 0.159
xen hell 1_5-7 bu1.xml | 7 | 0.158
polybius 6 16-30 bu1.xml | 6 | 0.154
polybius1 1-9 2017.xml | 4 | 0.154
dion hal 1.1-15 bu2.xml | 7 | 0.152
thuc 1 121-146 bu3.xml | 8 | 0.148
demosthenes 18 51-100 bu1.xml | 6 | 0.148
lysias 15.xml | 1 | 0.145
polybius 9_1-20 bu1.xml | 8 | 0.145
thuc 1 21-40 bu4.xml | 5 | 0.133
polybius1 50-59 2017.xml | 4 | 0.132
Demosthenes 4 Phil1 bu1.xml | 5 | 0.127
antiphon 6 bu2.xml | 5 | 0.125
xen cyr 8_5-7 bu1.xml | 6 | 0.123
athen13 10-19 jan 15.xml | 3 | 0.123
hdt 1 170-189 bu2 2019.xml | 4 | 0.122
athen13 10-19 2019.xml | 3 | 0.121
josephus BJ 1.11-15 bu1.xml | 5 | 0.121
polybius1 40-49 2017.xml | 4 | 0.116
plutarch lycurgus 1-15 bu4.xml | 6 | 0.112
polybius 10_36-49 bu1.xml | 5 | 0.111
athen12 60-69 jan 15.xml | 3 | 0.107
josephus BJ 1.6-10 bu1.xml | 5 | 0.107
athen12 60-69 2019.xml | 3 | 0.107
polybius 2_1-10 bu1.xml | 3 | 0.106
polybius 10_1-10 bu1.xml | 3 | 0.103
polybius 6 2-15 bu1.xml | 5 | 0.098
polybius1 60-69 2017.xml | 3 | 0.096
athen12 70-81 2019.xml | 3 | 0.096
athen12 70-81 jan 15.xml | 3 | 0.095
demosthenes 46 tree.xml | 2 | 0.092
Aristotle Politics book 1 bu1.xml | 7 | 0.091
polybius 10_11-20 bu1.xml | 3 | 0.088
thuc 1 1-20 bu5.xml | 3 | 0.088
Plut Alcib 18-39 bu1.xml | 6 | 0.086
hdt 1 60-79 bu2 2019.xml | 3 | 0.083
athen13 60-69 jan 15.xml | 2 | 0.083
athen13 60-69 2019.xml | 2 | 0.083
hdt 1 40-59 bu2 2019.xml | 2 | 0.082
Polybius 21_21-30 bu1.xml | 3 | 0.081
athen13 30-39 2019.xml | 2 | 0.079
athen13 30-39 jan 15.xml | 2 | 0.079
thuc 3.21-40 bu1.xml | 3 | 0.076
Lysias 12 bu1.xml | 4 | 0.071
hdt 1 190-216 bu2 2019.xml | 3 | 0.07
Plut Alcib 1-17 bu1.xml | 3 | 0.067
thuc 3.1-20 bu1.xml | 2 | 0.067
dion hal 1.76-90 bu1.xml | 4 | 0.066
hdt 1 20-39 bu2 2019.xml | 2 | 0.066
polybius 2_21-30 bu2.xml | 2 | 0.065
polybius 2_31-40 bu2.xml | 2 | 0.065
athen13 80-89 jan 15.xml | 2 | 0.065
athen13 80-89 2019.xml | 2 | 0.065
dion hal 1.16-30 bu1.xml | 3 | 0.064
dion hal 1.31-45 bu1.xml | 3 | 0.063
polybius1 30-39 2017.xml | 2 | 0.062
plutarch alex fort aut virt bu2.xml | 6 | 0.061
Dem 59 Neaira 2019.xml | 6 | 0.057
dion hal 1.46-60 bu1.xml | 3 | 0.057
diodsic11_61-80 bu1.xml | 3 | 0.055
Polybius 21_1-10 bu1.xml | 1 | 0.054
polybius1 20-29 2017.xml | 2 | 0.053
hdt 1 80-99 bu5 2019.xml | 2 | 0.05
Aeschines 1 101-150 bu1.xml | 2 | 0.05
Appian BC 1.8-10 bu1.xml | 3 | 0.045
hdt 1 1-19 bu3 2019.xml | 1 | 0.039
xen cyr 1_1-2 bu1.xml | 1 | 0.039
athen13 70-79 2019.xml | 1 | 0.038
athen13 70-79 jan 15.xml | 1 | 0.038
Polybius 21_11-20 bu1.xml | 1 | 0.037
polybius1 80-88 2017.xml | 1 | 0.037
polybius 2_41-50 bu1.xml | 1 | 0.037
Lysias 1 bu1.xml | 1 | 0.035
thuc 1 81-100 bu2.xml | 1 | 0.032
thuc 1 101-120 bu2.xml | 1 | 0.032
Appian BC 1.11-14 bu1.xml | 2 | 0.032
polybius1 10-19 2017.xml | 1 | 0.03
Appian BC 1.0-1.4 bu1.xml | 2 | 0.028
ps xen ath pol bu1.xml | 1 | 0.027
Aeschines 1 151-196 bu1.xml | 1 | 0.027
ps xen ath pol bu2.xml | 1 | 0.027
Polybius 21_31-47 bu1.xml | 1 | 0.025
polybius 10_21-35 bu2.xml | 1 | 0.024
dion hal 1.61-75 bu1.xml | 1 | 0.02
Appian BC 1.5-7 bu1.xml | 1 | 0.017
diodsic11_21-40 bu2.xml | 1 | 0.017
diodsic 11_1-20 bu4.xml | 1 | 0.016


