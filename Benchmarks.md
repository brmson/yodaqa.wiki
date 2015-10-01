This page contains a variety of benchmark results
of various features on various domains.
To keep the size of this page in check,
we remove obsolete measurements (either abandoned

Each dataset has train and test splits.  Our primary comparison factor
is **AP Recall (APR)** and **Mean Reciprocal Rank (MRR)** on the test split
(see below).
(When talking to outsiders, accuracy-at-one is the easiest measure to use,
but it is much more noisy than MRR, so it's brittle for day-to-day evaluation.)
Unless otherwise specified,
our models are always retrained on the train split before measuring accuracy
on the test split.

We are benchmarking on several datasets from two basic families.
The TREC-based questions are general factoid questions of wide variety
and character, answerable primarily from Wikipedia:

  * **curated** (https://github.com/brmson/dataset-factoid-curated)
    is a cleaned up version of the TREC dataset with some IRC-based
    questions from early user testing also added in.
    *This is our primary "general QA" benchmark.*
  * **large2180** (in dev branch of https://github.com/brmson/dataset-factoid-curated)
    is a larger version of the TREC dataset, that mixes in some noisy question
    to the curated dataset in the interest of having more data to train on.
    We use this dataset to test how our machine learning scales up.
  * **trecnew-raw** (in dev branch of https://github.com/brmson/dataset-factoid-curated)
    has just a test split and contains factoid questions like in **curated**,
    but not their cleaned up and filtered version, allowing a more realistic
    comparison with the "old" programs from the TREC challenges.
    We rarely use this dataset, just for some final benchmarks when writing papers.

Raw measurements for various historical commits are available from
http://pasky.or.cz/dev/brmson/yodaqa-eval/ ...

The other family of datasets is originally based on WebQuestions,
exhibiting more monotonous questions modelled around the Freebase
knowledge base and always asking for entities (not for example for
numbers):

  * **wq** (https://github.com/brmson/dataset-factoid-webquestions)
    is the main WebQuestions dataset, following the original train
    and test splits, just in a cleaned up format etc.
    We do not test on this dataset regularly, mainly due to its size.

  * **movies?** (https://github.com/brmson/dataset-factoid-movies),
    at this point **moviesC**, is filtered just to (mostly) questions
    from WebQuestions that pertain movies, but enriched with many more
    questions asked by our users that also often ask for numbers or
    other more complex questions, contain typos, etc.
    We also checked Google's performance on these (https://github.com/brmson/google-qa).
    *This is another of our current primary benchmarks.*

Raw measurements for various historical commits are available from
http://pasky.or.cz/dev/brmson/yodaqa-movies-eval/ ...


Typically, our tests are done using ``data/eval/train-and-eval.sh``.
When we need to benchmark without retraining, we use something like:

	data/eval/_multistage-traineval.sh . trecnew-raw-test 0 0

Each split+commit combination results in three lines of
``data/eval/tsvout-stats.sh`` output.  The important line for us
is the one with the commit prefixed by **u** as that's the initial
pipeline stage (followup stages create user-friendly output, but
typicaly senselessly overfit).

The format of each line is:

	dataset-split commit  commitdate Commit message          ans/irr/tot ACC1%/ APR% mrr 0.mrr avgtime xyz

*ans* and *ACC1* is the accuracy-at-one --- number (and percentage)
of questions where the top answer is correct
(since we attempt to answer all questions, this would be precision@100
in DeepQA parlance).
*APR* is Answer Production Recall,
i.e. number of questions where the correct answer
is generated as a hypothesis.
*MRR* is the mean of reciprocial rank over all questions; a question
with top answer correct will have RR=1, a question with second answer
correct will have RR=0.5, etc.
Ignore the avgtime, it's currently garbage, unfortunately.


Baselines
---------

### TREC-based baseline

We use the **master** branch to measure TREC-based QA.

**v1.2** --- curated APR **77.2%**, MRR **0.439**; large2180 APR **74.8%**, MRR **0.411**:

	curated-test  0296763 2015-08-30 data/ml/biocrf/model... 146/287/430 34.0%/66.7% mrr 0.431 avgtime 2392.096
	curated-test u0296763 2015-08-30 data/ml/biocrf/model... 152/332/430 35.3%/77.2% mrr 0.439 avgtime 2157.916
	curated-test v0296763 2015-08-30 data/ml/biocrf/model... 151/287/430 35.1%/66.7% mrr 0.440 avgtime 2343.056
	curated-trai  0296763 2015-08-30 data/ml/biocrf/model... 290/303/430 67.4%/70.5% mrr 0.689 avgtime 3887.648
	curated-trai u0296763 2015-08-30 data/ml/biocrf/model... 181/332/430 42.1%/77.2% mrr 0.503 avgtime 3595.703
	curated-trai v0296763 2015-08-30 data/ml/biocrf/model... 257/303/430 59.8%/70.5% mrr 0.644 avgtime 3816.893
	large2180-te  0296763 2015-08-30 data/ml/biocrf/model... 224/439/694 32.3%/63.3% mrr 0.402 avgtime 3326.777
	large2180-te u0296763 2015-08-30 data/ml/biocrf/model... 233/519/694 33.6%/74.8% mrr 0.411 avgtime 2994.481
	large2180-te v0296763 2015-08-30 data/ml/biocrf/model... 221/439/694 31.8%/63.3% mrr 0.399 avgtime 3260.786
	large2180-tr  0296763 2015-08-30 data/ml/biocrf/model... 735/925/1479 49.7%/62.5% mrr 0.551 avgtime 7906.924
	large2180-tr u0296763 2015-08-30 data/ml/biocrf/model... 485/1052/1479 32.8%/71.1% mrr 0.406 avgtime 7057.941
	large2180-tr v0296763 2015-08-30 data/ml/biocrf/model... 586/925/1479 39.6%/62.5% mrr 0.477 avgtime 7726.841

**v1.1** --- curated APR **77.2%**, MRR **0.409**; large2180 APR **74.8%**, MRR **0.398**:

	curated-test  76cc1af 2015-08-26 Merge branch 'master... 134/284/430 31.2%/66.0% mrr 0.405 avgtime 3460.146
	curated-test u76cc1af 2015-08-26 Merge branch 'master... 135/332/430 31.4%/77.2% mrr 0.409 avgtime 3231.877
	curated-test v76cc1af 2015-08-26 Merge branch 'master... 127/284/430 29.5%/66.0% mrr 0.397 avgtime 3411.869
	curated-trai  76cc1af 2015-08-26 Merge branch 'master... 301/306/430 70.0%/71.2% mrr 0.705 avgtime 5815.394
	curated-trai u76cc1af 2015-08-26 Merge branch 'master... 199/333/430 46.3%/77.4% mrr 0.538 avgtime 5533.997
	curated-trai v76cc1af 2015-08-26 Merge branch 'master... 281/306/430 65.3%/71.2% mrr 0.677 avgtime 5747.069
	large2180-te  76cc1af 2015-08-26 Merge branch 'master... 222/443/694 32.0%/63.8% mrr 0.408 avgtime 3622.175
	large2180-te u76cc1af 2015-08-26 Merge branch 'master... 218/519/694 31.4%/74.8% mrr 0.398 avgtime 3285.847
	large2180-te v76cc1af 2015-08-26 Merge branch 'master... 235/443/694 33.9%/63.8% mrr 0.416 avgtime 3556.244
	large2180-tr  76cc1af 2015-08-26 Merge branch 'master... 752/927/1479 50.8%/62.7% mrr 0.558 avgtime 8455.257
	large2180-tr u76cc1af 2015-08-26 Merge branch 'master... 498/1051/1479 33.7%/71.1% mrr 0.412 avgtime 7622.098
	large2180-tr v76cc1af 2015-08-26 Merge branch 'master... 616/927/1479 41.6%/62.7% mrr 0.491 avgtime 8287.513
	trecnew-raw-      ovt 2015-08-29 Merge branch 'master... 121/233/447 27.1%/52.1% mrr 0.346 avgtime 3756.961
	trecnew-raw-      ovt 2015-08-29 Merge branch 'master... 118/272/447 26.4%/60.9% mrr 0.325 avgtime 3496.736
	trecnew-raw-      ovt 2015-08-29 Merge branch 'master... 123/233/447 27.5%/52.1% mrr 0.345 avgtime 3681.780

**v1.0** (the first YodaQA paper) --- curated APR **79.3%**, MRR **0.420**:

	curated-test  0ae3b79 2015-04-14 Merge branch 'master... 137/292/430 31.9%/67.9% mrr 0.413 avgtime 6767.419
	curated-test u0ae3b79 2015-04-14 Merge branch 'master... 139/341/430 32.3%/79.3% mrr 0.420 avgtime 6549.246
	curated-test v0ae3b79 2015-04-14 Merge branch 'master... 138/292/430 32.1%/67.9% mrr 0.418 avgtime 6687.020
	curated-trai  0ae3b79 2015-04-14 Merge branch 'master... 152/283/430 35.3%/65.8% mrr 0.454 avgtime 6566.500
	curated-trai u0ae3b79 2015-04-14 Merge branch 'master... 131/329/430 30.5%/76.5% mrr 0.392 avgtime 6358.768
	curated-trai v0ae3b79 2015-04-14 Merge branch 'master... 155/283/430 36.0%/65.8% mrr 0.456 avgtime 6492.669
	trecnew-raw-      ovt 2015-04-14 Merge branch 'master... 118/237/447 26.4%/53.0% mrr 0.333 avgtime 6213.230
	trecnew-raw-      ovt 2015-04-14 Merge branch 'master... 112/278/447 25.1%/62.2% mrr 0.323 avgtime 6056.471
	trecnew-raw-      ovt 2015-04-14 Merge branch 'master... 112/237/447 25.1%/53.0% mrr 0.326 avgtime 6159.455


### d/live baseline

We don't do day-to-day development on this baseline, but this section
records performance evolution on the Bing-enabled version running at
http://live.ailao.eu/.

Version running up to 2015-09-18:

	large2180-te  f04cce6 2015-07-21 Merge branch 'master... 264/520/694 38.0%/74.9% mrr 0.477 avgtime 6248.368
	large2180-te uf04cce6 2015-07-21 Merge branch 'master... 230/587/694 33.1%/84.6% mrr 0.430 avgtime 5976.657
	large2180-te vf04cce6 2015-07-21 Merge branch 'master... 259/520/694 37.3%/74.9% mrr 0.474 avgtime 6166.965
	large2180-tr  f04cce6 2015-07-21 Merge branch 'master... 599/1052/1479 40.5%/71.1% mrr 0.498 avgtime 12523.736
	large2180-tr uf04cce6 2015-07-21 Merge branch 'master... 510/1191/1479 34.5%/80.5% mrr 0.437 avgtime 11852.452
	large2180-tr vf04cce6 2015-07-21 Merge branch 'master... 585/1052/1479 39.6%/71.1% mrr 0.490 avgtime 12329.911

v1.2 with Bing search (live since 2015-09-18):

	curated-test  e5ed8a5 2015-09-10 Added one minute tim... 178/319/430 41.4%/74.2% mrr 0.500 avgtime 5827.692
	curated-test ue5ed8a5 2015-09-10 Added one minute tim... 167/360/430 38.8%/83.7% mrr 0.481 avgtime 5635.870
	curated-test ve5ed8a5 2015-09-10 Added one minute tim... 177/319/430 41.2%/74.2% mrr 0.502 avgtime 5779.753
	curated-trai  e5ed8a5 2015-09-10 Added one minute tim... 328/336/430 76.3%/78.1% mrr 0.772 avgtime 7043.856
	curated-trai ue5ed8a5 2015-09-10 Added one minute tim... 196/364/430 45.6%/84.7% mrr 0.549 avgtime 6767.992
	curated-trai ve5ed8a5 2015-09-10 Added one minute tim... 289/336/430 67.2%/78.1% mrr 0.720 avgtime 6963.149
	large2180-te  e5ed8a5 2015-09-10 Added one minute tim... 253/492/694 36.5%/70.9% mrr 0.456 avgtime 6951.470
	large2180-te ue5ed8a5 2015-09-10 Added one minute tim... 235/557/694 33.9%/80.3% mrr 0.433 avgtime 6608.611
	large2180-te ve5ed8a5 2015-09-10 Added one minute tim... 253/492/694 36.5%/70.9% mrr 0.455 avgtime 6857.989
	large2180-tr  e5ed8a5 2015-09-10 Added one minute tim... 813/1013/1479 55.0%/68.5% mrr 0.605 avgtime 21314.917
	large2180-tr ue5ed8a5 2015-09-10 Added one minute tim... 531/1152/1479 35.9%/77.9% mrr 0.445 avgtime 20472.813
	large2180-tr ve5ed8a5 2015-09-10 Added one minute tim... 667/1013/1479 45.1%/68.5% mrr 0.535 avgtime 21075.419


### WebQuestions-based baseline

We primarily use the **d/movies** branch for WebQuestions style
questions - this branch has disabled enwiki as a data source since
our primary motivation in the movies-based questions is QA just on
structured knowledge bases.

Also note that the pipeline phase1 (v- prefixed commits) actually
seems non-overfitted here.  We didn't factor that into our reports
or benchmark instructions yet --- for simplicity to keep the common
approach for both TREC and WQ based scenarios.  We'll probably drop
this soon, though.

**v1.2**, **v1.1** (both same results) --- moviesC APR **75.5%**, MRR **0.494**; wq APR **67.3%**, MRR **0.425**:

	moviesC-test  a770e5f 2015-08-21 Mark: label-lookup 1... 102/168/233 43.8%/72.1% mrr 0.509 avgtime 585.312
	moviesC-test ua770e5f 2015-08-21 Mark: label-lookup 1... 95/176/233 40.8%/75.5% mrr 0.494 avgtime 447.181
	moviesC-test va770e5f 2015-08-21 Mark: label-lookup 1... 104/168/233 44.6%/72.1% mrr 0.517 avgtime 530.785
	moviesC-trai  a770e5f 2015-08-21 Mark: label-lookup 1... 313/388/542 57.7%/71.6% mrr 0.629 avgtime 1463.521
	moviesC-trai ua770e5f 2015-08-21 Mark: label-lookup 1... 240/399/542 44.3%/73.6% mrr 0.522 avgtime 1176.910
	moviesC-trai va770e5f 2015-08-21 Mark: label-lookup 1... 287/388/542 53.0%/71.6% mrr 0.596 avgtime 1351.434
	wq-test-ovt-  8795cd0 2015-08-27 Merge remote-trackin... 757/1257/2032 37.3%/61.9% mrr 0.445 avgtime 5117.716
	wq-test-ovt- u8795cd0 2015-08-27 Merge remote-trackin... 699/1368/2032 34.4%/67.3% mrr 0.425 avgtime 4516.366
	wq-test-ovt- v8795cd0 2015-08-27 Merge remote-trackin... 749/1257/2032 36.9%/61.9% mrr 0.443 avgtime 4922.379
	wq-train-ovt  8795cd0 2015-08-27 Merge remote-trackin... 1702/2486/3778 45.1%/65.8% mrr 0.522 avgtime 22590.390
	wq-train-ovt u8795cd0 2015-08-27 Merge remote-trackin... 1519/2658/3778 40.2%/70.4% mrr 0.477 avgtime 21017.841
	wq-train-ovt v8795cd0 2015-08-27 Merge remote-trackin... 1673/2486/3778 44.3%/65.8% mrr 0.510 avgtime 22058.533


Feature Experiments
-------------------

This section will be probably quite fluid.

### v1.2 Property Selection Experiments

Mb model trained on curated: no improvement

	curated-test  cd209ba 2015-09-18 Mbprop.txt: Retraine... 143/288/430 33.3%/67.0% mrr 0.423 avgtime 2269.243
	curated-test ucd209ba 2015-09-18 Mbprop.txt: Retraine... 152/332/430 35.3%/77.2% mrr 0.432 avgtime 2036.526
	curated-test vcd209ba 2015-09-18 Mbprop.txt: Retraine... 143/288/430 33.3%/67.0% mrr 0.424 avgtime 2221.116
	curated-trai  cd209ba 2015-09-18 Mbprop.txt: Retraine... 296/303/430 68.8%/70.5% mrr 0.696 avgtime 2967.843
	curated-trai ucd209ba 2015-09-18 Mbprop.txt: Retraine... 180/332/430 41.9%/77.2% mrr 0.500 avgtime 2678.160
	curated-trai vcd209ba 2015-09-18 Mbprop.txt: Retraine... 265/303/430 61.6%/70.5% mrr 0.657 avgtime 2896.898

Mb model trained on moviesCl --- on moviesC, MRR **0.522**; on WebQuestions, MRR **0.434**:

	moviesC-test  012f889 2015-09-17 Mbprop.txt: Retrain ... 105/166/233 45.1%/71.2% mrr 0.520 avgtime 1902.403
	moviesC-test u012f889 2015-09-17 Mbprop.txt: Retrain ... 105/176/233 45.1%/75.5% mrr 0.522 avgtime 1755.262
	moviesC-test v012f889 2015-09-17 Mbprop.txt: Retrain ... 101/166/233 43.3%/71.2% mrr 0.516 avgtime 1845.850
	moviesC-trai  012f889 2015-09-17 Mbprop.txt: Retrain ... 326/389/542 60.1%/71.8% mrr 0.645 avgtime 2065.050
	moviesC-trai u012f889 2015-09-17 Mbprop.txt: Retrain ... 252/399/542 46.5%/73.6% mrr 0.544 avgtime 1744.837
	moviesC-trai v012f889 2015-09-17 Mbprop.txt: Retrain ... 286/389/542 52.8%/71.8% mrr 0.598 avgtime 1941.225
	wq-test-ovt-  2030bc9 2015-09-18 AnswerScoreDecisionF... 764/1260/2032 37.6%/62.0% mrr 0.448 avgtime 4613.716
	wq-test-ovt- u2030bc9 2015-09-18 AnswerScoreDecisionF... 724/1370/2032 35.6%/67.4% mrr 0.434 avgtime 4013.146
	wq-test-ovt- v2030bc9 2015-09-18 AnswerScoreDecisionF... 764/1260/2032 37.6%/62.0% mrr 0.448 avgtime 4417.588
	wq-train-ovt  2030bc9 2015-09-18 AnswerScoreDecisionF... 1723/2503/3778 45.6%/66.3% mrr 0.526 avgtime 8731.070
	wq-train-ovt u2030bc9 2015-09-18 AnswerScoreDecisionF... 1543/2659/3778 40.8%/70.4% mrr 0.483 avgtime 7157.478
	wq-train-ovt v2030bc9 2015-09-18 AnswerScoreDecisionF... 1646/2503/3778 43.6%/66.3% mrr 0.510 avgtime 8201.585

Mb model trained on wq --- interestingly, this is universally worse than on moviesC (though better than baseline):

	moviesC-test  dc291ac 2015-09-18 Mbprop.txt: Retrain ... 98/166/233 42.1%/71.2% mrr 0.503 avgtime 1014.365
	moviesC-test udc291ac 2015-09-18 Mbprop.txt: Retrain ... 96/176/233 41.2%/75.5% mrr 0.497 avgtime 870.054
	moviesC-test vdc291ac 2015-09-18 Mbprop.txt: Retrain ... 102/166/233 43.8%/71.2% mrr 0.511 avgtime 959.096
	moviesC-trai  dc291ac 2015-09-18 Mbprop.txt: Retrain ... 320/391/542 59.0%/72.1% mrr 0.639 avgtime 2587.140
	moviesC-trai udc291ac 2015-09-18 Mbprop.txt: Retrain ... 250/399/542 46.1%/73.6% mrr 0.538 avgtime 2268.156
	moviesC-trai vdc291ac 2015-09-18 Mbprop.txt: Retrain ... 293/391/542 54.1%/72.1% mrr 0.608 avgtime 2465.522
	wq-test-ovt-  dc291ac 2015-09-18 Mbprop.txt: Retrain ... 766/1268/2032 37.7%/62.4% mrr 0.449 avgtime 3365.208
	wq-test-ovt- udc291ac 2015-09-18 Mbprop.txt: Retrain ... 714/1370/2032 35.1%/67.4% mrr 0.430 avgtime 2776.371
	wq-test-ovt- vdc291ac 2015-09-18 Mbprop.txt: Retrain ... 746/1268/2032 36.7%/62.4% mrr 0.445 avgtime 3171.726
	wq-train-ovt  dc291ac 2015-09-18 Mbprop.txt: Retrain ... 1726/2511/3778 45.7%/66.5% mrr 0.528 avgtime 8694.214
	wq-train-ovt udc291ac 2015-09-18 Mbprop.txt: Retrain ... 1519/2659/3778 40.2%/70.4% mrr 0.479 avgtime 7125.927
	wq-train-ovt vdc291ac 2015-09-18 Mbprop.txt: Retrain ... 1646/2511/3778 43.6%/66.5% mrr 0.510 avgtime 8158.951

### Fbpath Experiments

Model for branched fbpaths trained on master branch (with both structured and unstructured):

	curated-test  88085fb 2015-09-18 Added sparql query f... 141/286/430 32.8%/66.5% mrr 0.413 avgtime 4148.075
	curated-test u88085fb 2015-09-18 Added sparql query f... 135/329/430 31.4%/76.5% mrr 0.408 avgtime 3921.207
	curated-test v88085fb 2015-09-18 Added sparql query f... 146/286/430 34.0%/66.5% mrr 0.427 avgtime 4081.619
	curated-trai  88085fb 2015-09-18 Added sparql query f... 299/304/430 69.5%/70.7% mrr 0.700 avgtime 4844.747
	curated-trai u88085fb 2015-09-18 Added sparql query f... 181/332/430 42.1%/77.2% mrr 0.506 avgtime 4556.272
	curated-trai v88085fb 2015-09-18 Added sparql query f... 255/304/430 59.3%/70.7% mrr 0.644 avgtime 4752.346
	moviesC-test  88085fb 2015-09-18 Added sparql query f... 108/178/233 46.4%/76.4% mrr 0.553 avgtime 2511.970
	moviesC-test u88085fb 2015-09-18 Added sparql query f... 92/197/233 39.5%/84.5% mrr 0.499 avgtime 2358.390
	moviesC-test v88085fb 2015-09-18 Added sparql query f... 109/178/233 46.8%/76.4% mrr 0.557 avgtime 2466.820
	moviesC-trai  88085fb 2015-09-18 Added sparql query f... 398/427/542 73.4%/78.8% mrr 0.754 avgtime 5399.823
	moviesC-trai u88085fb 2015-09-18 Added sparql query f... 249/465/542 45.9%/85.8% mrr 0.553 avgtime 5033.969
	moviesC-trai v88085fb 2015-09-18 Added sparql query f... 335/427/542 61.8%/78.8% mrr 0.688 avgtime 5286.623

Training on d/movies, with only structured sources:

	moviesC-test  58e6f15 2015-09-18 Added sparql query f... 107/165/233 45.9%/70.8% mrr 0.525 avgtime 867.315
	moviesC-test u58e6f15 2015-09-18 Added sparql query f... 100/177/233 42.9%/76.0% mrr 0.506 avgtime 745.413
	moviesC-test v58e6f15 2015-09-18 Added sparql query f... 99/165/233 42.5%/70.8% mrr 0.507 avgtime 820.195
	moviesC-trai  58e6f15 2015-09-18 Added sparql query f... 311/382/542 57.4%/70.5% mrr 0.624 avgtime 1593.686
	moviesC-trai u58e6f15 2015-09-18 Added sparql query f... 240/394/542 44.3%/72.7% mrr 0.518 avgtime 1308.988
	moviesC-trai v58e6f15 2015-09-18 Added sparql query f... 284/382/542 52.4%/70.5% mrr 0.586 avgtime 1479.523

d/movies + f/property-movies:

	moviesC-test  82127fb 2015-09-21 Merge remote-trackin... 105/167/233 45.1%/71.7% mrr 0.522 avgtime 859.591
	moviesC-test u82127fb 2015-09-21 Merge remote-trackin... 99/177/233 42.5%/76.0% mrr 0.511 avgtime 734.601
	moviesC-test v82127fb 2015-09-21 Merge remote-trackin... 108/167/233 46.4%/71.7% mrr 0.530 avgtime 812.619
	moviesC-trai  82127fb 2015-09-21 Merge remote-trackin... 321/385/542 59.2%/71.0% mrr 0.636 avgtime 1580.068
	moviesC-trai u82127fb 2015-09-21 Merge remote-trackin... 255/394/542 47.0%/72.7% mrr 0.541 avgtime 1292.447
	moviesC-trai v82127fb 2015-09-21 Merge remote-trackin... 296/385/542 54.6%/71.0% mrr 0.602 avgtime 1469.397

### Concept Classifier Experiments

f/labels-classify branch to improve entity linking performance.

Current state (with the classifier using parameters as stored in that commit):

	moviesC-test  6fdfea0 2015-09-30 Merge branch 'f/labe... 95/154/233 40.8%/66.1% mrr 0.474 avgtime 499.823
	moviesC-test u6fdfea0 2015-09-30 Merge branch 'f/labe... 96/165/233 41.2%/70.8% mrr 0.474 avgtime 368.893
	moviesC-test v6fdfea0 2015-09-30 Merge branch 'f/labe... 95/154/233 40.8%/66.1% mrr 0.471 avgtime 444.174
	moviesC-trai  6fdfea0 2015-09-30 Merge branch 'f/labe... 298/373/542 55.0%/68.8% mrr 0.603 avgtime 1130.185
	moviesC-trai u6fdfea0 2015-09-30 Merge branch 'f/labe... 230/381/542 42.4%/70.3% mrr 0.505 avgtime 850.582
	moviesC-trai v6fdfea0 2015-09-30 Merge branch 'f/labe... 279/373/542 51.5%/68.8% mrr 0.574 avgtime 1011.128

Without the top-5 restriction:

	moviesC-test  ee501bb 2015-09-30 Experiment: Disable ... 107/170/233 45.9%/73.0% mrr 0.526 avgtime 632.164
	moviesC-test uee501bb 2015-09-30 Experiment: Disable ... 102/180/233 43.8%/77.3% mrr 0.512 avgtime 485.298
	moviesC-test vee501bb 2015-09-30 Experiment: Disable ... 105/170/233 45.1%/73.0% mrr 0.525 avgtime 575.647
	moviesC-trai  ee501bb 2015-09-30 Experiment: Disable ... 329/401/542 60.7%/74.0% mrr 0.655 avgtime 1586.507
	moviesC-trai uee501bb 2015-09-30 Experiment: Disable ... 259/410/542 47.8%/75.6% mrr 0.551 avgtime 1273.196
	moviesC-trai vee501bb 2015-09-30 Experiment: Disable ... 293/401/542 54.1%/74.0% mrr 0.615 avgtime 1465.984

With top-5 per clue instead of top-5 total:

	moviesC-test  36942ad 2015-09-30 CluesToConcepts: Fil... 106/164/233 45.5%/70.4% mrr 0.525 avgtime 496.340
	moviesC-test u36942ad 2015-09-30 CluesToConcepts: Fil... 106/176/233 45.5%/75.5% mrr 0.530 avgtime 361.547
	moviesC-test v36942ad 2015-09-30 CluesToConcepts: Fil... 106/164/233 45.5%/70.4% mrr 0.529 avgtime 440.034
	moviesC-trai  36942ad 2015-09-30 CluesToConcepts: Fil... 324/399/542 59.8%/73.6% mrr 0.649 avgtime 1198.090
	moviesC-trai u36942ad 2015-09-30 CluesToConcepts: Fil... 260/406/542 48.0%/74.9% mrr 0.558 avgtime 907.253
	moviesC-trai v36942ad 2015-09-30 CluesToConcepts: Fil... 300/399/542 55.4%/73.6% mrr 0.621 avgtime 1078.025

Updating the score feature to contain classifier output:

	moviesC-test  5d2c4c4 2015-09-30 Merge remote-trackin... 105/164/233 45.1%/70.4% mrr 0.521 avgtime 475.806
	moviesC-test u5d2c4c4 2015-09-30 Merge remote-trackin... 102/176/233 43.8%/75.5% mrr 0.517 avgtime 330.033
	moviesC-test v5d2c4c4 2015-09-30 Merge remote-trackin... 108/164/233 46.4%/70.4% mrr 0.524 avgtime 419.815
	moviesC-trai  5d2c4c4 2015-09-30 Merge remote-trackin... 324/398/542 59.8%/73.4% mrr 0.645 avgtime 1108.730
	moviesC-trai u5d2c4c4 2015-09-30 Merge remote-trackin... 260/406/542 48.0%/74.9% mrr 0.555 avgtime 817.373
	moviesC-trai v5d2c4c4 2015-09-30 Merge remote-trackin... 298/398/542 55.0%/73.4% mrr 0.615 avgtime 987.876

Top 3 is much worse.  Removing top5 restriction:

	moviesC-test  ccf35e4 2015-09-30 CluesToConcepts: Pro... 104/170/233 44.6%/73.0% mrr 0.525 avgtime 630.622
	moviesC-test uccf35e4 2015-09-30 CluesToConcepts: Pro... 106/180/233 45.5%/77.3% mrr 0.532 avgtime 485.724
	moviesC-test vccf35e4 2015-09-30 CluesToConcepts: Pro... 103/170/233 44.2%/73.0% mrr 0.525 avgtime 575.579
	moviesC-trai  ccf35e4 2015-09-30 CluesToConcepts: Pro... 326/399/542 60.1%/73.6% mrr 0.651 avgtime 1573.871
	moviesC-trai uccf35e4 2015-09-30 CluesToConcepts: Pro... 259/410/542 47.8%/75.6% mrr 0.555 avgtime 1257.217
	moviesC-trai vccf35e4 2015-09-30 CluesToConcepts: Pro... 301/399/542 55.5%/73.6% mrr 0.619 avgtime 1453.219

Top 5 with max-score per concept:

	moviesC-test  c88c801 2015-10-01 CluesToConcepts: Use... 100/166/233 42.9%/71.2% mrr 0.509 avgtime 453.911
	moviesC-test uc88c801 2015-10-01 CluesToConcepts: Use... 104/176/233 44.6%/75.5% mrr 0.525 avgtime 325.579
	moviesC-test vc88c801 2015-10-01 CluesToConcepts: Use... 104/166/233 44.6%/71.2% mrr 0.522 avgtime 399.907
	moviesC-trai  c88c801 2015-10-01 CluesToConcepts: Use... 321/397/542 59.2%/73.2% mrr 0.645 avgtime 1107.993
	moviesC-trai uc88c801 2015-10-01 CluesToConcepts: Use... 255/406/542 47.0%/74.9% mrr 0.549 avgtime 825.427
	moviesC-trai vc88c801 2015-10-01 CluesToConcepts: Use... 298/397/542 55.0%/73.2% mrr 0.615 avgtime 990.393

Removing top5 restriction now:

	moviesC-test  fb58877 2015-10-01 CluesToConcepts: Pro... 102/170/233 43.8%/73.0% mrr 0.518 avgtime 623.777
	moviesC-test ufb58877 2015-10-01 CluesToConcepts: Pro... 100/180/233 42.9%/77.3% mrr 0.519 avgtime 478.693
	moviesC-test vfb58877 2015-10-01 CluesToConcepts: Pro... 103/170/233 44.2%/73.0% mrr 0.526 avgtime 568.874
	moviesC-trai  fb58877 2015-10-01 CluesToConcepts: Pro... 321/399/542 59.2%/73.6% mrr 0.647 avgtime 1552.976
	moviesC-trai ufb58877 2015-10-01 CluesToConcepts: Pro... 257/410/542 47.4%/75.6% mrr 0.551 avgtime 1236.578
	moviesC-trai vfb58877 2015-10-01 CluesToConcepts: Pro... 298/399/542 55.0%/73.6% mrr 0.615 avgtime 1432.990

Inst. of top5, include only concepts with p>0.5:

	moviesC-test  c78bb40 2015-10-01 CluesToConcepts: Ign... 81/135/233 34.8%/57.9% mrr 0.409 avgtime 298.411
	moviesC-test uc78bb40 2015-10-01 CluesToConcepts: Ign... 83/145/233 35.6%/62.2% mrr 0.417 avgtime 185.678
	moviesC-test vc78bb40 2015-10-01 CluesToConcepts: Ign... 80/135/233 34.3%/57.9% mrr 0.413 avgtime 246.232
	moviesC-trai  c78bb40 2015-10-01 CluesToConcepts: Ign... 264/321/542 48.7%/59.2% mrr 0.527 avgtime 676.335
	moviesC-trai uc78bb40 2015-10-01 CluesToConcepts: Ign... 202/325/542 37.3%/60.0% mrr 0.437 avgtime 441.667
	moviesC-trai vc78bb40 2015-10-01 CluesToConcepts: Ign... 242/321/542 44.6%/59.2% mrr 0.496 avgtime 570.315

Concepts with p>0.25:

	moviesC-test  d1d8279 2015-10-01 CluesToConcepts: Ign... 87/146/233 37.3%/62.7% mrr 0.446 avgtime 319.162
	moviesC-test ud1d8279 2015-10-01 CluesToConcepts: Ign... 91/157/233 39.1%/67.4% mrr 0.454 avgtime 200.610
	moviesC-test vd1d8279 2015-10-01 CluesToConcepts: Ign... 93/146/233 39.9%/62.7% mrr 0.464 avgtime 265.448
	moviesC-trai  d1d8279 2015-10-01 CluesToConcepts: Ign... 297/355/542 54.8%/65.5% mrr 0.588 avgtime 740.900
	moviesC-trai ud1d8279 2015-10-01 CluesToConcepts: Ign... 224/362/542 41.3%/66.8% mrr 0.486 avgtime 489.878
	moviesC-trai vd1d8279 2015-10-01 CluesToConcepts: Ign... 270/355/542 49.8%/65.5% mrr 0.555 avgtime 628.950



Hold-out Experiments
--------------------

### v1.1 TREC Hold-out Experiments

Note that the label-lookup, dectrees changes introduced before v1.1 did not
improve performance on curated, but did improve movies, webquestions and
large2180.

**v1.1** with 12 inst. of 6 search results per IR query --- curated APR **80.0%**, MRR **0.440** (but ~12s -> 20s per question):

	curated-test  5768167 2015-08-29 AnswerScoreDecisionF... 138/290/430 32.1%/67.4% mrr 0.425 avgtime 5754.981
	curated-test u5768167 2015-08-29 AnswerScoreDecisionF... 152/344/430 35.3%/80.0% mrr 0.440 avgtime 5465.723  
	curated-test v5768167 2015-08-29 AnswerScoreDecisionF... 139/290/430 32.3%/67.4% mrr 0.427 avgtime 5705.498  
	curated-trai  597b437 2015-08-28 SolrFullPrimarySearc... 300/308/430 69.8%/71.6% mrr 0.706 avgtime 4601.686
	curated-trai u597b437 2015-08-28 SolrFullPrimarySearc... 194/344/430 45.1%/80.0% mrr 0.532 avgtime 4255.334  
	curated-trai v597b437 2015-08-28 SolrFullPrimarySearc... 284/308/430 66.0%/71.6% mrr 0.685 avgtime 4530.166  

**v1.1** without IR from enwiki --- curated APR **42.1%**, MRR **0.253** (but ~2.5s per question):

	curated-test  8795cd0 2015-08-27 Merge remote-trackin... 91/156/430 21.2%/36.3% mrr 0.254 avgtime 1085.359
	curated-test u8795cd0 2015-08-27 Merge remote-trackin... 85/181/430 19.8%/42.1% mrr 0.253 avgtime 939.621
	curated-test v8795cd0 2015-08-27 Merge remote-trackin... 88/156/430 20.5%/36.3% mrr 0.253 avgtime 1037.196
	curated-trai  8795cd0 2015-08-27 Merge remote-trackin... 165/184/430 38.4%/42.8% mrr 0.398 avgtime 863.772
	curated-trai u8795cd0 2015-08-27 Merge remote-trackin... 129/188/430 30.0%/43.7% mrr 0.339 avgtime 671.766
	curated-trai v8795cd0 2015-08-27 Merge remote-trackin... 154/184/430 35.8%/42.8% mrr 0.382 avgtime 795.719

**v1.1** without IR from structured knowledge bases (DBpedia, Freebase) --- curated APR **70.7%**, MRR **0.378**:

	curated-test  a9bf875 2015-08-29 YodaQA: -structured ... 103/273/430 24.0%/63.5% mrr 0.336 avgtime 2271.578
	curated-test ua9bf875 2015-08-29 YodaQA: -structured ... 124/304/430 28.8%/70.7% mrr 0.378 avgtime 2073.512
	curated-test va9bf875 2015-08-29 YodaQA: -structured ... 100/273/430 23.3%/63.5% mrr 0.337 avgtime 2201.423
	curated-trai  a9bf875 2015-08-29 YodaQA: -structured ... 291/292/430 67.7%/67.9% mrr 0.678 avgtime 2735.233
	curated-trai ua9bf875 2015-08-29 YodaQA: -structured ... 198/314/430 46.0%/73.0% mrr 0.522 avgtime 2475.768
	curated-trai va9bf875 2015-08-29 YodaQA: -structured ... 262/292/430 60.9%/67.9% mrr 0.641 avgtime 2638.769

**v1.1** without answer typing using external resources (WordNet, DBpedia) --- curated APR **77.2%**, MRR **0.394**:

	curated-test  e36e53c 2015-08-29 AnswerAnalysis: Disa... 116/279/430 27.0%/64.9% mrr 0.373 avgtime 1768.499
	curated-test ue36e53c 2015-08-29 AnswerAnalysis: Disa... 132/332/430 30.7%/77.2% mrr 0.394 avgtime 1564.041 
	curated-test ve36e53c 2015-08-29 AnswerAnalysis: Disa... 118/279/430 27.4%/64.9% mrr 0.380 avgtime 1723.894
	curated-trai  e36e53c 2015-08-29 AnswerAnalysis: Disa... 298/303/430 69.3%/70.5% mrr 0.698 avgtime 2563.871  
	curated-trai ue36e53c 2015-08-29 AnswerAnalysis: Disa... 196/333/430 45.6%/77.4% mrr 0.530 avgtime 2302.198
	curated-trai ve36e53c 2015-08-29 AnswerAnalysis: Disa... 267/303/430 62.1%/70.5% mrr 0.657 avgtime 2496.949  

**v1.1** without entity linking --- curated APR **68.1%**, MRR **0.318**:

	curated-test  ecb30e3 2015-08-29 QuestionAnalysis: -C... 90/261/430 20.9%/60.7% mrr 0.298 avgtime 1624.336
	curated-test uecb30e3 2015-08-29 QuestionAnalysis: -C... 96/293/430 22.3%/68.1% mrr 0.318 avgtime 1451.379
	curated-test vecb30e3 2015-08-29 QuestionAnalysis: -C... 91/261/430 21.2%/60.7% mrr 0.307 avgtime 1577.783  
	curated-trai  ecb30e3 2015-08-29 QuestionAnalysis: -C... 277/280/430 64.4%/65.1% mrr 0.648 avgtime 2008.781
	curated-trai uecb30e3 2015-08-29 QuestionAnalysis: -C... 187/299/430 43.5%/69.5% mrr 0.496 avgtime 1788.493
	curated-trai vecb30e3 2015-08-29 QuestionAnalysis: -C... 262/280/430 60.9%/65.1% mrr 0.626 avgtime 1942.117

**v1.1** without decision forest and label-lookup --- curated APR **79.3%**, MRR **0.436**; large2180 APR **76.5%**, MRR **0.399**:

	curated-test  20ab096 2015-07-28 Merge commit '0e52a1... 124/286/430 28.8%/66.5% mrr 0.386 avgtime 5522.054
	curated-test u20ab096 2015-07-28 Merge commit '0e52a1... 150/341/430 34.9%/79.3% mrr 0.436 avgtime 5242.850
	curated-test v20ab096 2015-07-28 Merge commit '0e52a1... 121/286/430 28.1%/66.5% mrr 0.382 avgtime 5428.800
	curated-trai  20ab096 2015-07-28 Merge commit '0e52a1... 198/298/430 46.0%/69.3% mrr 0.546 avgtime 4790.583
	curated-trai u20ab096 2015-07-28 Merge commit '0e52a1... 154/332/430 35.8%/77.2% mrr 0.458 avgtime 4522.161
	curated-trai v20ab096 2015-07-28 Merge commit '0e52a1... 188/298/430 43.7%/69.3% mrr 0.531 avgtime 4697.530
	large2180-te  20ab096 2015-07-28 Merge commit '0e52a1... 187/438/694 26.9%/63.1% mrr 0.357 avgtime 3614.539
	large2180-te u20ab096 2015-07-28 Merge commit '0e52a1... 218/531/694 31.4%/76.5% mrr 0.399 avgtime 3338.304
	large2180-te v20ab096 2015-07-28 Merge commit '0e52a1... 181/438/694 26.1%/63.1% mrr 0.351 avgtime 3526.321
	large2180-tr  20ab096 2015-07-28 Merge commit '0e52a1... 425/905/1479 28.7%/61.2% mrr 0.373 avgtime 12576.337
	large2180-tr u20ab096 2015-07-28 Merge commit '0e52a1... 415/1058/1479 28.1%/71.5% mrr 0.366 avgtime 11938.729
	large2180-tr v20ab096 2015-07-28 Merge commit '0e52a1... 408/905/1479 27.6%/61.2% mrr 0.367 avgtime 12385.858

**v1.1** without decision forest, with label-lookup --- curated APR **77.2%**, MRR **0.413**; large2180 APR **74.8%**, MRR **0.399**:

	curated-test  a6ee873 2015-08-21 Mark: label-lookup 1... 119/281/430 27.7%/65.3% mrr 0.372 avgtime 2388.535
	curated-test ua6ee873 2015-08-21 Mark: label-lookup 1... 140/332/430 32.6%/77.2% mrr 0.413 avgtime 2170.687
	curated-test va6ee873 2015-08-21 Mark: label-lookup 1... 114/281/430 26.5%/65.3% mrr 0.367 avgtime 2321.839
	curated-trai  a6ee873 2015-08-21 Mark: label-lookup 1... 183/296/430 42.6%/68.8% mrr 0.521 avgtime 3267.536
	curated-trai ua6ee873 2015-08-21 Mark: label-lookup 1... 165/333/430 38.4%/77.4% mrr 0.464 avgtime 2986.020
	curated-trai va6ee873 2015-08-21 Mark: label-lookup 1... 184/296/430 42.8%/68.8% mrr 0.520 avgtime 3175.556
	large2180-te  a6ee873 2015-08-21 Mark: label-lookup 1... 216/430/694 31.1%/62.0% mrr 0.386 avgtime 29212.673
	large2180-te ua6ee873 2015-08-21 Mark: label-lookup 1... 221/519/694 31.8%/74.8% mrr 0.399 avgtime 28906.655
	large2180-te va6ee873 2015-08-21 Mark: label-lookup 1... 208/430/694 30.0%/62.0% mrr 0.382 avgtime 29153.467
	large2180-tr  a6ee873 2015-08-21 Mark: label-lookup 1... 465/895/1479 31.4%/60.5% mrr 0.404 avgtime 40675.033
	large2180-tr ua6ee873 2015-08-21 Mark: label-lookup 1... 454/1051/1479 30.7%/71.1% mrr 0.381 avgtime 39922.785
	large2180-tr va6ee873 2015-08-21 Mark: label-lookup 1... 476/895/1479 32.2%/60.5% mrr 0.407 avgtime 40524.531

**v1.1** without a CRF-based passage answer producer --- curated APR **77.2%**, MRR **0.433**; large2180 APR **74.8%**, MRR **0.399**:

	curated-test  3fd576a 2015-08-29 PassageAnalysis: -BI... 145/286/430 33.7%/66.5% mrr 0.431 avgtime 2982.463
	curated-test u3fd576a 2015-08-29 PassageAnalysis: -BI... 150/332/430 34.9%/77.2% mrr 0.433 avgtime 2742.708
	curated-test v3fd576a 2015-08-29 PassageAnalysis: -BI... 153/286/430 35.6%/66.5% mrr 0.445 avgtime 2911.970
	curated-trai  3fd576a 2015-08-29 PassageAnalysis: -BI... 297/303/430 69.1%/70.5% mrr 0.697 avgtime 2634.163
	curated-trai u3fd576a 2015-08-29 PassageAnalysis: -BI... 176/332/430 40.9%/77.2% mrr 0.491 avgtime 2315.214
	curated-trai v3fd576a 2015-08-29 PassageAnalysis: -BI... 258/303/430 60.0%/70.5% mrr 0.645 avgtime 2531.022
	large2180-te  3fd576a 2015-08-29 PassageAnalysis: -BI... 217/446/694 31.3%/64.3% mrr 0.408 avgtime 3381.604
	large2180-te u3fd576a 2015-08-29 PassageAnalysis: -BI... 215/519/694 31.0%/74.8% mrr 0.399 avgtime 3048.320
	large2180-te v3fd576a 2015-08-29 PassageAnalysis: -BI... 217/446/694 31.3%/64.3% mrr 0.407 avgtime 3290.635
	large2180-tr  3fd576a 2015-08-29 PassageAnalysis: -BI... 723/910/1479 48.9%/61.5% mrr 0.541 avgtime 8509.359
	large2180-tr u3fd576a 2015-08-29 PassageAnalysis: -BI... 474/1050/1479 32.0%/71.0% mrr 0.399 avgtime 7668.941
	large2180-tr v3fd576a 2015-08-29 PassageAnalysis: -BI... 605/910/1479 40.9%/61.5% mrr 0.478 avgtime 8273.441

Let's explore the impact of CRF a little further, comparing **v1.1**
that has disabled NP-based answer hypothesis generator (7d7b24d) with
one that has *in addition* the CRF disabled (5a7ae5e) --- then, we can
finally see a small MRR and APR drop showing that CRF contributes something:

	curated-test  7d7b24d 2015-08-30 PassageAnalysis: -Ca... 117/253/430 27.2%/58.8% mrr 0.359 avgtime 1985.050
	curated-test u7d7b24d 2015-08-30 PassageAnalysis: -Ca... 125/279/430 29.1%/64.9% mrr 0.375 avgtime 1801.975
	curated-test v7d7b24d 2015-08-30 PassageAnalysis: -Ca... 121/253/430 28.1%/58.8% mrr 0.369 avgtime 1919.153
	curated-trai  7d7b24d 2015-08-30 PassageAnalysis: -Ca... 305/308/430 70.9%/71.6% mrr 0.712 avgtime 2452.001
	curated-trai u7d7b24d 2015-08-30 PassageAnalysis: -Ca... 211/319/430 49.1%/74.2% mrr 0.564 avgtime 2211.858
	curated-trai v7d7b24d 2015-08-30 PassageAnalysis: -Ca... 274/308/430 63.7%/71.6% mrr 0.673 avgtime 2360.485

	curated-test  5a7ae5e 2015-08-30 PassageAnalysis: als... 132/248/430 30.7%/57.7% mrr 0.377 avgtime 1774.094
	curated-test u5a7ae5e 2015-08-30 PassageAnalysis: als... 128/273/430 29.8%/63.5% mrr 0.371 avgtime 1586.492
	curated-test v5a7ae5e 2015-08-30 PassageAnalysis: als... 136/248/430 31.6%/57.7% mrr 0.386 avgtime 1705.106
	curated-trai  5a7ae5e 2015-08-30 PassageAnalysis: als... 266/276/430 61.9%/64.2% mrr 0.627 avgtime 1903.655
	curated-trai u5a7ae5e 2015-08-30 PassageAnalysis: als... 165/288/430 38.4%/67.0% mrr 0.462 avgtime 1667.754
	curated-trai v5a7ae5e 2015-08-30 PassageAnalysis: als... 229/276/430 53.3%/64.2% mrr 0.578 avgtime 1813.072

So, could it be that CRF is useless with the other generators
mixed in?
That is curious, let's try **v1.1** with retrained CRF model --- oh, curated APR **72.%**, MRR **0.439**; large2180 APR **74.8%**, MRR **0.411**; oops:

	curated-test  0296763 2015-08-30 data/ml/biocrf/model... 146/287/430 34.0%/66.7% mrr 0.431 avgtime 2392.096
	curated-test u0296763 2015-08-30 data/ml/biocrf/model... 152/332/430 35.3%/77.2% mrr 0.439 avgtime 2157.916
	curated-test v0296763 2015-08-30 data/ml/biocrf/model... 151/287/430 35.1%/66.7% mrr 0.440 avgtime 2343.056
	curated-trai  0296763 2015-08-30 data/ml/biocrf/model... 290/303/430 67.4%/70.5% mrr 0.689 avgtime 3887.648
	curated-trai u0296763 2015-08-30 data/ml/biocrf/model... 181/332/430 42.1%/77.2% mrr 0.503 avgtime 3595.703
	curated-trai v0296763 2015-08-30 data/ml/biocrf/model... 257/303/430 59.8%/70.5% mrr 0.644 avgtime 3816.893
	large2180-te  0296763 2015-08-30 data/ml/biocrf/model... 224/439/694 32.3%/63.3% mrr 0.402 avgtime 3326.777
	large2180-te u0296763 2015-08-30 data/ml/biocrf/model... 233/519/694 33.6%/74.8% mrr 0.411 avgtime 2994.481
	large2180-te v0296763 2015-08-30 data/ml/biocrf/model... 221/439/694 31.8%/63.3% mrr 0.399 avgtime 3260.786
	large2180-tr  0296763 2015-08-30 data/ml/biocrf/model... 735/925/1479 49.7%/62.5% mrr 0.551 avgtime 7906.924
	large2180-tr u0296763 2015-08-30 data/ml/biocrf/model... 485/1052/1479 32.8%/71.1% mrr 0.406 avgtime 7057.941
	large2180-tr v0296763 2015-08-30 data/ml/biocrf/model... 586/925/1479 39.6%/62.5% mrr 0.477 avgtime 7726.841

So the whole issue is that at some point, we had to retrain this
and forgot.  It is too late to fix this for **v1.1**, so we will
tag the retrained version as **v1.2** right after that.

### v1.1 WebQuestions Hold-out Experiments

**v1.2** without answer typing using external resources (WordNet, DBpedia) --- wq MRR **0.422**
(so, this kind of typing is not very important when we already know the originating property):

	wq-test-ovt-  4acbefc 2015-09-07 AnswerAnalysis: Disa... 732/1242/2032 36.0%/61.1% mrr 0.433 avgtime 3195.309
	wq-test-ovt- u4acbefc 2015-09-07 AnswerAnalysis: Disa... 705/1368/2032 34.7%/67.3% mrr 0.422 avgtime 2743.912
	wq-test-ovt- v4acbefc 2015-09-07 AnswerAnalysis: Disa... 747/1242/2032 36.8%/61.1% mrr 0.438 avgtime 3042.177
	wq-train-ovt  4acbefc 2015-09-07 AnswerAnalysis: Disa... 1655/2479/3778 43.8%/65.6% mrr 0.511 avgtime 8228.916
	wq-train-ovt u4acbefc 2015-09-07 AnswerAnalysis: Disa... 1501/2658/3778 39.7%/70.4% mrr 0.472 avgtime 6979.765
	wq-train-ovt v4acbefc 2015-09-07 AnswerAnalysis: Disa... 1635/2479/3778 43.3%/65.6% mrr 0.502 avgtime 7784.849

**v1.1** without decision forest and label-lookup --- moviesC APR **72.1%**, MRR **0.449**:

	moviesC-test  fb80dc3 2015-08-20 data/eval/moviesC-*:... 92/157/233 39.5%/67.4% mrr 0.483 avgtime 842.395
	moviesC-test ufb80dc3 2015-08-20 data/eval/moviesC-*:... 81/168/233 34.8%/72.1% mrr 0.449 avgtime 710.244
	moviesC-test vfb80dc3 2015-08-20 data/eval/moviesC-*:... 93/157/233 39.9%/67.4% mrr 0.483 avgtime 789.272
	moviesC-trai  fb80dc3 2015-08-20 data/eval/moviesC-*:... 205/350/542 37.8%/64.6% mrr 0.462 avgtime 1686.444
	moviesC-trai ufb80dc3 2015-08-20 data/eval/moviesC-*:... 185/379/542 34.1%/69.9% mrr 0.429 avgtime 1432.278
	moviesC-trai vfb80dc3 2015-08-20 data/eval/moviesC-*:... 207/350/542 38.2%/64.6% mrr 0.466 avgtime 1588.147

**v1.1** without decision forest, with label-lookup --- moviesC APR **75.5%**, MRR **0.468**; wq APR **67.3%**, MRR **0.408**:

	moviesC-test  0d660b4 2015-08-27 Merge remote-trackin... 94/161/233 40.3%/69.1% mrr 0.490 avgtime 788.321
	moviesC-test u0d660b4 2015-08-27 Merge remote-trackin... 86/176/233 36.9%/75.5% mrr 0.468 avgtime 656.824
	moviesC-test v0d660b4 2015-08-27 Merge remote-trackin... 94/161/233 40.3%/69.1% mrr 0.497 avgtime 735.070
	moviesC-trai  0d660b4 2015-08-27 Merge remote-trackin... 217/365/542 40.0%/67.3% mrr 0.487 avgtime 1417.650
	moviesC-trai u0d660b4 2015-08-27 Merge remote-trackin... 185/399/542 34.1%/73.6% mrr 0.438 avgtime 1148.684
	moviesC-trai v0d660b4 2015-08-27 Merge remote-trackin... 215/365/542 39.7%/67.3% mrr 0.482 avgtime 1315.276
	wq-test-ovt-  0d660b4 2015-08-27 Merge remote-trackin... 730/1232/2032 35.9%/60.6% mrr 0.433 avgtime 3639.533
	wq-test-ovt- u0d660b4 2015-08-27 Merge remote-trackin... 665/1368/2032 32.7%/67.3% mrr 0.408 avgtime 3095.558
	wq-test-ovt- v0d660b4 2015-08-27 Merge remote-trackin... 728/1232/2032 35.8%/60.6% mrr 0.431 avgtime 3462.939
	wq-train-ovt  0d660b4 2015-08-27 Merge remote-trackin... 1525/2441/3778 40.4%/64.6% mrr 0.478 avgtime 11511.939
	wq-train-ovt u0d660b4 2015-08-27 Merge remote-trackin... 1416/2658/3778 37.5%/70.4% mrr 0.456 avgtime 10022.556
	wq-train-ovt v0d660b4 2015-08-27 Merge remote-trackin... 1498/2441/3778 39.7%/64.6% mrr 0.474 avgtime 11056.607

**v1.1+enwiki** with decision forest and label-lookup (just as a curious experiment) --- moviesC APR **84.5%**, MRR **0.506**; wq APR **78.3%**, MRR **0.431**:

	moviesC-test  52cdd6c 2015-08-28 AnswerScoreDecisionF... 112/177/233 48.1%/76.0% mrr 0.565 avgtime 1738.979
	moviesC-test u52cdd6c 2015-08-28 AnswerScoreDecisionF... 94/197/233 40.3%/84.5% mrr 0.506 avgtime 1581.404
	moviesC-test v52cdd6c 2015-08-28 AnswerScoreDecisionF... 112/177/233 48.1%/76.0% mrr 0.568 avgtime 1703.425
	moviesC-trai  52cdd6c 2015-08-28 AnswerScoreDecisionF... 388/431/542 71.6%/79.5% mrr 0.749 avgtime 4379.111
	moviesC-trai u52cdd6c 2015-08-28 AnswerScoreDecisionF... 246/470/542 45.4%/86.7% mrr 0.553 avgtime 4003.825
	moviesC-trai v52cdd6c 2015-08-28 AnswerScoreDecisionF... 352/431/542 64.9%/79.5% mrr 0.704 avgtime 4288.703
	wq-test-ovt-  94ba475 2015-08-26 Merge branch 'f/labe... 792/1339/2032 39.0%/65.9% mrr 0.466 avgtime 10818.454
	wq-test-ovt- u94ba475 2015-08-26 Merge branch 'f/labe... 696/1591/2032 34.3%/78.3% mrr 0.431 avgtime 10039.444
	wq-test-ovt- v94ba475 2015-08-26 Merge branch 'f/labe... 778/1339/2032 38.3%/65.9% mrr 0.464 avgtime 10634.258
	wq-train-ovt  94ba475 2015-08-26 Merge branch 'f/labe... 1622/2664/3778 42.9%/70.5% mrr 0.512 avgtime 54641.405
	wq-train-ovt u94ba475 2015-08-26 Merge branch 'f/labe... 1451/3057/3778 38.4%/80.9% mrr 0.473 avgtime 52529.836
	wq-train-ovt v94ba475 2015-08-26 Merge branch 'f/labe... 1637/2664/3778 43.3%/70.5% mrr 0.515 avgtime 54082.333
