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

CrossWikis dataset experiments
------------------------------
Using the CrossWikis dataset in a WebApi, we gain the the correct label and it's probability given the query string. We tried several strategies on the moviesC-train dataset.

The reference questionDump using the latest (21.9.2015) yodaQA pull and live label lookup, sorted by dbpedia popularity
 
	:: per-question statistics (macro measure)
	exact match: 251 questions (46.310%)
	partial_match (extra): 154 questions (28.413%)
	partial_match (missing): 68 questions (12.546%)
	not found: 69 questions (12.731%)
	precision 57.873%, recall 81.857%, F1 60.845%
	
	:: per-entity statistics (micro measure)
	precision: 585/3520, 16.619% 
	recall: 585/721, 81.137% 
	F1 27.588%	
   
The reference questionDump, but we only take the top 5 global concepts, sorted by dbpedia popularity

	:: per-question statistics (macro measure)
	exact match: 251 questions (46.310%)
	partial_match (extra): 119 questions (21.956%)
	partial_match (missing): 75 questions (13.838%)
	not found: 97 questions (17.897%)
	precision 58.964%, recall 76.076%, F1 62.255%
	
	:: per-entity statistics (micro measure)
	precision: 537/1295, 41.467% 
	recall: 537/721, 74.480% 
	F1 53.274%

The sqlite label lookup, without capitalization, sorted by dbpedia popularity (we  set edit distance to 0), All concepts per clue, take all concepts after sort

	dist = 0
	score = popularity
	uall concepts per clue
	:: per-question statistics (macro measure)
	exact match: 135 questions (24.908%)
	partial_match (extra): 172 questions (31.734%)
	partial_match (missing): 84 questions (15.498%)
	not found: 146 questions (26.937%)
	precision 41.930%, recall 72.817%, F1 46.205%
	
	:: per-entity statistics (micro measure)
	precision: 524/2892, 18.119% 
	recall: 524/721, 72.677% 
	F1 29.006%

The sqlite label lookup, with capitalization, sorted by dbpedia popularity (we  set edit distance to 0), All concepts per clue, take all concepts after sort

	dist = 0
	score = popularity
	:: per-question statistics (macro measure)
	exact match: 183 questions (33.764%)
	partial_match (extra): 198 questions (36.531%)
	partial_match (missing): 61 questions (11.255%)
	not found: 92 questions (16.974%)
	precision 50.895%, recall 88.653%, F1 56.069%
	
	:: per-entity statistics (micro measure)
	precision: 643/3379, 19.029% 
	recall: 643/721, 89.182% 
	F1 31.366%

The sqlite label lookup, with capitalization, sorted by dbpedia popularity (we  set edit distance to 0), All concepts per clue, take top5 concepts after sort

	dist = 0
	score = popularity
	all concepts per clue
	:: per-question statistics (macro measure)
	exact match: 183 questions (33.764%)
	partial_match (extra): 159 questions (29.336%)
	partial_match (missing): 81 questions (14.945%)
	not found: 111 questions (20.480%)
	precision 52.114%, recall 80.658%, F1 57.672%
	
	:: per-entity statistics (micro measure)
	precision: 573/1432, 40.014% 
	recall: 573/721, 79.473% 
	F1 53.228%

The sqlite label lookup, with capitalization, sorted by dbpedia popularity (we  set edit distance to 0), 1 concept per clue, take top5 concepts after sort

	1 concept per clue
	:: per-question statistics (macro measure)
	exact match: 274 questions (50.554%)
	partial_match (extra): 69 questions (12.731%)
	partial_match (missing): 71 questions (13.100%)
	not found: 126 questions (23.247%)
	precision 65.293%, recall 70.572%, F1 66.174%
	
	:: per-entity statistics (micro measure)
	precision: 506/692, 73.121% 
	recall: 506/721, 70.180% 
	F1 71.621%

The sqlite label lookup, with capitalization, sorted by CrossWiki probability (we set edit distance to 0), 1 concept per clue, take top5 concepts after sort

	dist = 0
	score = probability
	1 concept per clue
	:: per-question statistics (macro measure)
	exact match: 274 questions (50.554%)
	partial_match (extra): 69 questions (12.731%)
	partial_match (missing): 72 questions (13.284%)
	not found: 125 questions (23.063%)
	precision 65.252%, recall 70.664%, F1 66.131%
	
	:: per-entity statistics (micro measure)
	precision: 506/708, 71.469% 
	recall: 506/721, 70.180% 
	F1 70.819%

The sqlite label lookup, with capitalization, sorted by 1 - probability (we set edit distance to 0), 1 concept per clue, take top5 concepts after sort

	dist = 0
	score = 1 - probability
	1 concept per clue
	:: per-question statistics (macro measure)
	exact match: 274 questions (50.554%)
	partial_match (extra): 63 questions (11.624%)
	partial_match (missing): 68 questions (12.546%)
	not found: 135 questions (24.908%)
	precision 64.986%, recall 69.188%, F1 65.689%
	
	:: per-entity statistics (micro measure)
	precision: 496/633, 78.357% 
	recall: 496/721, 68.793% 
	F1 73.264%

Sqlite + fuzzy label lookup
sorted by logistic regression classifier
take top 5

	:: per-question statistics (macro measure)
	exact match: 251 questions (46.310%)
	partial_match (extra): 124 questions (22.878%)
	partial_match (missing): 79 questions (14.576%)
	not found: 88 questions (16.236%)
	precision 59.361%, recall 77.552%, F1 62.726%

	:: per-entity statistics (micro measure)
	precision: 547/1371, 39.898% 
	recall: 547/721, 75.867% 
	F1 52.294%

Sqlite + fuzzy label lookup
took only concepts with probability from classifier higher than 0.5

	:: per-question statistics (macro measure)
	exact match: 224 questions (41.328%)
	partial_match (extra): 10 questions (1.845%)
	partial_match (missing): 97 questions (17.897%)
	not found: 211 questions (38.930%)
	precision 59.314%, recall 52.460%, F1 54.125%

	:: per-entity statistics (micro measure)
	precision: 367/414, 88.647% 
	recall: 367/721, 50.902% 
	F1 64.670%
