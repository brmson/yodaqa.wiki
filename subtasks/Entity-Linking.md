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

The reference questionDump using the latest (21.9.2015) yodaQA pull and local label lookup, sorted by dbpedia popularity
 
	dist = dist
	score = popularity	
	exact match: 252 questions
	partial_match: 221 questions
	not found: 69 questions
	partial or exact match: 87.2693726937% questions
	precision 81.765%, recall 57.919%, F1 60.845%

	:: per-entity statistics (micro measure)
	precision: 584/647, 90.2627511592% 
	recall: 584/3891, 15.0089951169% 
	F1 25.738%	
   
The sqlite label lookup, with no capitalization, sorted by dbpedia popularity (we simply used the probability as edit distance), 1 concept per clue

	dist = probability
	score = dbpedia popularity
	:: per-question statistics (macro measure)
	exact match: 198 questions
	partial_match: 145 questions
	not found: 199 questions
	partial or exact match: 63.2841328413% questions
	precision 51.008%, recall 55.197%, F1 50.923%

	:: per-entity statistics (micro measure)
	precision: 391/853, 45.8382180539% 
	recall: 391/721, 54.2302357836% 
	F1 49.682%

The sqlite label lookup, with capitalization, sorted by dbpedia popularity (we simply used the probability as edit distance), 1 concept per clue

	dist = probability
	score = dbpedia popularity
	:: per-question statistics (macro measure)
	exact match: 274 questions
	partial_match: 144 questions
	not found: 124 questions
	partial or exact match: 77.1217712177% questions
	precision 65.088%, recall 70.941%, F1 65.878%

	:: per-entity statistics (micro measure)
	precision: 508/922, 55.0976138829% 
	recall: 508/721, 70.4576976422% 
	F1 61.838%

The sqlite label lookup, with capitalization, sorted by dbpedia popularity (we simply used the probability as edit distance), 1 concept per clue, take only top 5 concepts after global sort

	dist = probability
	score = dbpedia popularity
	:: per-question statistics (macro measure)
	exact match: 274 questions
	partial_match: 142 questions
	not found: 126 questions
	partial or exact match: 76.7527675277% questions
	precision 65.293%, recall 70.572%, F1 66.174%

	:: per-entity statistics (micro measure)
	precision: 506/692, 73.1213872832% 
	recall: 506/721, 70.1803051318% 
	F1 71.621%

The sqlite label lookup, with capitalization, sorted by probability (we set edit distance to 0), 1 concept per clue, take only top 5 concepts after global sort

	dist = 0
	score = probability
	:: per-question statistics (macro measure)
	exact match: 274 questions
	partial_match: 143 questions
	not found: 125 questions
	partial or exact match: 76.9372693727% questions
	precision 65.252%, recall 70.664%, F1 66.131%

	:: per-entity statistics (micro measure)
	precision: 506/708, 71.4689265537% 
	recall: 506/721, 70.1803051318% 
	F1 70.819%
	

The sqlite label lookup, with capitalization, sorted by dbpedia popularity (we set edit distance to 1-probability), 1 concept per clue, take only top 5 concepts after global sort
	
	dist = 1 - probability
	score = popularity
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


The sqlite label lookup, with capitalization, sorted by 1 - probability (we set edit distance to 0), 1 concept per clue, take only top 5 concepts after global sort

	dist = 0
	score = 1 - probability
	:: per-question statistics (macro measure)
	exact match: 274 questions
	partial_match: 133 questions
	not found: 135 questions
	partial or exact match: 75.0922509225% questions
	precision 64.986%, recall 69.188%, F1 65.689%

	:: per-entity statistics (micro measure)
	precision: 496/633, 78.3570300158% 
	recall: 496/721, 68.7933425798% 
	F1 73.264%