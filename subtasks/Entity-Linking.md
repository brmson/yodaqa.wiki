Entity Linking
==============

A specific task is identifying concepts in the question and linking them
to Wikipedia articles.  This task is commonly referred to as "entity linking"
(or "concept mapping" in some contexts).  Two problems are (i) recognition
(NER) and (ii) disambiguation (NED) - i.e. finding a string that refers to
some concept (is "how i met your mother" a concept? is "partner" a concept?
is "mrs.  obama" a concept?), then figuring out what specific concept it
refers to ("oscar" is an award, movie, oscar wilde, ...?).

We measure specific performance on this task based on golden standard dataset
of moviesC train split (**moviesC-concepts**, in dataset-factoid-movies),
created by Nguyen Hoang Long.  Metrics can be micro/macro recall, precision
and recall of linked entities.  Micro- metrics are usually used for
task development, macro- metrics are useful for evaluating all-system impact.

XXX: At the point we start doing any serious tuning and machine learning,
we should split the dataset to devtest, trainmodel and val splits.

Impact
------

On v1.2, the impact of entity linking as measured on moviesC-concepts:

	:: answer MRR per entity error type (wΔ is MRR drop against correct weighted by question proportion)
	MRR for questions with exact match of concepts: 0.622
	MRR for questions with superfluous concepts:    0.512 (wΔ 0.023)
	MRR for questions with missing concepts:        0.427 (wΔ 0.019)
	MRR for questions with no concepts at all:      0.007 (wΔ 0.058)
	total MRR: 0.521


Baseline Approach [v1.2]
------------------------

Generate clues - all nouns, NPs, NEs, the SV, LAT, Subject.  Look up each
clue in DBpedia, fuzzy lookup with edit distance le 3.  Edit dist smaller
than 1 for whitespace, interpunction, 's edits; fixed 0.5 for case change.
No disambiguation is performed; all matched articles (of the same edit
distance) are considered.  In case of exact matches, sub-strings of a match
are not searched again.

The fuzzy search does not do exhaustive edit distance, just sorted list
approximation.  In general, this baseline is inspired by
[Yao: Lean question answering over freebase from scratch (2015)](http://www.aclweb.org/anthology/N15-3014).

Code references: CluesToConcepts, DBpediaTitles, label-lookup.

Performance (``concept_linking_performance.py``):

	:: per-question statistics (macro measure)
	exact match: 324 questions (59.779%)
	partial_match (extra): 113 questions (20.849%)
	partial_match (missing): 54 questions (9.963%)
	not found: 51 questions (9.410%)
	precision 68.144%, recall 86.285%, F1 70.291%

	:: per-entity statistics (micro measure)
	precision: 619/2890, 21.419% 
	recall: 619/721, 85.853% 
	F1 34.284%

Investigated Alternatives
-------------------------

### DBpedia Spotlight

DBpedia Spotlight is a popular de facto reference in simple QA pipelines,
apparently (e.g. some QALD, BioASQ contestants used it).  It can do
both NER and NED, at once or separately.

Using DBpedia Spotlight should be pretty easy and might improve baseline
significantly,
though manual inspection shows that it also makes a lot of errors.
**Work in progress** (just measuring moviesC-concepts impact for starters)
by Roman now.

**Outlook:** Augmenting DBpedia Spotlight (opensource) with our POS-tagging / deep
parsing info (so that "win" is not translated to some baseballist
with given name "Win") might be interesting.  We might also include
word embeddings (almost ready).  This should improve both NER and NED
performance.  But we first need to verify no better openly available
alternative exists.

performance(''spotlight_performance.py'')

	:: per-question statistics
	exact match: 90 questions
	partial_match: 270 questions
	not found: 182 questions
	partial or exact match: 66.4206642066% questions
	precision 40.999%, recall 57.472%, F1 45.425%

	:: per-entity statistics
	precision: 406/767, 52.9335071708% 
	recall: 406/72,1 56.3106796117% 
	F1 54.570%

Other Ideas
-----------

**Custom CRF:** Training out own CRF for NER might be interesting
and low-effort.
We have a CRF implementation for answer production already anyway.
Compared to many other systems, we can leverage deep parse data.
This would help only with NER, not NED.

Extra set of entity labels: The CrossWikis dataset.  (As used in Bast
and Haussmann, 2015.)  Also includes some relevance prediction.
ClueWeb as processed by Google (ibid.) also contains popularity info.

**STAGG:** (2015 state-of-art on WebQuestions) Uses S-MART, proprietary
NER/NED by Microsoft.  Not open source.
http://www.cc.gatech.edu/~yyang319/download/yang-acl-2015.pdf

**FOX:** http://fox-demo.aksw.org/#!/home open source framework for NER+NED.
The demo is slow.  **AGDISTIS** for NED may be an option on its own.
But a few informal tries were not convincing - wrong and slow.

**IBM Watson:** Statistical true-casing; custom deep parser (ESG) and
relation extraction to predicate-argument structure (PAS); arguments
are entities.  Unclear how disambiguation is done.

TODO clean up and sort links below.

General entity linking reading list:
http://nlp.cs.rpi.edu/kbp/2014/elreading.html

The academically investigated entity linking task most similar to our
interactive QA seems to be entity linking in tweets.

NEEL challenge:
http://ceur-ws.org/Vol-1395/microposts2015_neel-challenge-report/microposts2015_neel-challenge-report.pdf

Overview of recent available systems:
https://github.com/AKSW/gerbil/wiki/Available-APIs-and-approaches

Other papers (TODO read and decide):

  * http://nlp.cs.rpi.edu/paper/elemnlp15.pdf
  * http://nlp.cs.rpi.edu/paper/edl2014overview.pdf
  * http://nlp.cs.rpi.edu/paper/amrel.pdf
  * http://nlp.cs.rpi.edu/paper/morphdecoding15.pdf
