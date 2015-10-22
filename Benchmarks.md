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

Master baseline --- curated APR **77.9%**, MRR **0.413**; large2180 APR **75.5%**, MRR **0.390**:

	curated-test  88f39c2 2015-10-19 Mbprop.txt: Retrain ... 138/279/430 32.1%/64.9% mrr 0.407 avgtime 2947.311
	curated-test u88f39c2 2015-10-19 Mbprop.txt: Retrain ... 144/335/430 33.5%/77.9% mrr 0.413 avgtime 2681.062
	curated-test v88f39c2 2015-10-19 Mbprop.txt: Retrain ... 144/279/430 33.5%/64.9% mrr 0.418 avgtime 2874.982
	curated-trai  88f39c2 2015-10-19 Mbprop.txt: Retrain ... 290/306/430 67.4%/71.2% mrr 0.691 avgtime 3725.780
	curated-trai u88f39c2 2015-10-19 Mbprop.txt: Retrain ... 169/335/430 39.3%/77.9% mrr 0.479 avgtime 3295.355
	curated-trai v88f39c2 2015-10-19 Mbprop.txt: Retrain ... 260/306/430 60.5%/71.2% mrr 0.649 avgtime 3611.334
	large2180-te  88f39c2 2015-10-19 Mbprop.txt: Retrain ... 218/435/694 31.4%/62.7% mrr 0.392 avgtime 4509.625
	large2180-te u88f39c2 2015-10-19 Mbprop.txt: Retrain ... 217/524/694 31.3%/75.5% mrr 0.390 avgtime 4223.223
	large2180-te v88f39c2 2015-10-19 Mbprop.txt: Retrain ... 207/435/694 29.8%/62.7% mrr 0.382 avgtime 4450.021
	large2180-tr  88f39c2 2015-10-19 Mbprop.txt: Retrain ... 729/916/1479 49.3%/61.9% mrr 0.544 avgtime 12199.161
	large2180-tr u88f39c2 2015-10-19 Mbprop.txt: Retrain ... 468/1063/1479 31.6%/71.9% mrr 0.398 avgtime 11243.693
	large2180-tr v88f39c2 2015-10-19 Mbprop.txt: Retrain ... 598/916/1479 40.4%/61.9% mrr 0.480 avgtime 12019.682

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

Current version:

	large2180-te  35a4484 2015-10-16 Merge branch 'master... 260/469/694 37.5%/67.6% mrr 0.454 avgtime 11034.758
	large2180-te u35a4484 2015-10-16 Merge branch 'master... 227/558/694 32.7%/80.4% mrr 0.422 avgtime 10687.774
	large2180-te v35a4484 2015-10-16 Merge branch 'master... 261/469/694 37.6%/67.6% mrr 0.452 avgtime 10955.408
	large2180-tr  35a4484 2015-10-16 Merge branch 'master... 759/996/1479 51.3%/67.3% mrr 0.581 avgtime 15775.905
	large2180-tr u35a4484 2015-10-16 Merge branch 'master... 483/1131/1479 32.7%/76.5% mrr 0.418 avgtime 14665.273
	large2180-tr v35a4484 2015-10-16 Merge branch 'master... 640/996/1479 43.3%/67.3% mrr 0.515 avgtime 15518.062

A bit later version:

	large2180-te  e5ed8a5 2015-09-10 Added one minute tim... 253/492/694 36.5%/70.9% mrr 0.456 avgtime 6951.470
	large2180-te ue5ed8a5 2015-09-10 Added one minute tim... 235/557/694 33.9%/80.3% mrr 0.433 avgtime 6608.611
	large2180-te ve5ed8a5 2015-09-10 Added one minute tim... 253/492/694 36.5%/70.9% mrr 0.455 avgtime 6857.989
	large2180-tr  e5ed8a5 2015-09-10 Added one minute tim... 813/1013/1479 55.0%/68.5% mrr 0.605 avgtime 21314.917
	large2180-tr ue5ed8a5 2015-09-10 Added one minute tim... 531/1152/1479 35.9%/77.9% mrr 0.445 avgtime 20472.813
	large2180-tr ve5ed8a5 2015-09-10 Added one minute tim... 667/1013/1479 45.1%/68.5% mrr 0.535 avgtime 21075.419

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

Master baseline --- moviesC APR **79.0%**, MRR **0.573**; wq APR **75.7%**, MRR **0.476**:

	moviesC-test  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 118/173/233 50.6%/74.2% mrr 0.577 avgtime 876.665
	moviesC-test u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 119/184/233 51.1%/79.0% mrr 0.573 avgtime 739.296
	moviesC-test v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 121/173/233 51.9%/74.2% mrr 0.585 avgtime 819.947
	moviesC-trai  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 379/438/542 69.9%/80.8% mrr 0.742 avgtime 1829.013
	moviesC-trai u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 290/444/542 53.5%/81.9% mrr 0.619 avgtime 1466.149
	moviesC-trai v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 347/438/542 64.0%/80.8% mrr 0.700 avgtime 1689.706

	moviesD-test  6c13b62 2015-10-19 +moviesD dataset... 127/190/260 48.8%/73.1% mrr 0.551 avgtime 630.581
	moviesD-test u6c13b62 2015-10-19 +moviesD dataset... 117/199/260 45.0%/76.5% mrr 0.531 avgtime 482.417
	moviesD-test v6c13b62 2015-10-19 +moviesD dataset... 124/190/260 47.7%/73.1% mrr 0.547 avgtime 571.359
	moviesD-trai  6c13b62 2015-10-19 +moviesD dataset... 425/485/624 68.1%/77.7% mrr 0.719 avgtime 2140.000
	moviesD-trai u6c13b62 2015-10-19 +moviesD dataset... 322/492/624 51.6%/78.8% mrr 0.595 avgtime 1735.939
	moviesD-trai v6c13b62 2015-10-19 +moviesD dataset... 364/485/624 58.3%/77.7% mrr 0.658 avgtime 1984.069

	wq-test-ovt-  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 863/1393/2032 42.5%/68.6% mrr 0.502 avgtime 5812.585
	wq-test-ovt- u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 795/1538/2032 39.1%/75.7% mrr 0.476 avgtime 5122.649
	wq-test-ovt- v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 857/1393/2032 42.2%/68.6% mrr 0.499 avgtime 5606.749
	wq-train-ovt  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 1906/2773/3778 50.4%/73.4% mrr 0.582 avgtime 17218.725
	wq-train-ovt u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 1689/2968/3778 44.7%/78.6% mrr 0.531 avgtime 15051.915
	wq-train-ovt v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 1839/2773/3778 48.7%/73.4% mrr 0.566 avgtime 16566.801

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
	uq-train-ovt v8795cd0 2015-08-27 Merge remote-trackin... 1673/2486/3778 44.3%/65.8% mrr 0.510 avgtime 22058.533


Feature Experiments
-------------------

This section will be probably quite fluid.

### v1.2 Property Selection Experiments

Mb model trained on curated: not too much improvement

	curated-test  88f39c2 2015-10-19 Mbprop.txt: Retrain ... 138/279/430 32.1%/64.9% mrr 0.407 avgtime 2947.311
	curated-test u88f39c2 2015-10-19 Mbprop.txt: Retrain ... 144/335/430 33.5%/77.9% mrr 0.413 avgtime 2681.062
	curated-test v88f39c2 2015-10-19 Mbprop.txt: Retrain ... 144/279/430 33.5%/64.9% mrr 0.418 avgtime 2874.982
	curated-trai  88f39c2 2015-10-19 Mbprop.txt: Retrain ... 290/306/430 67.4%/71.2% mrr 0.691 avgtime 3725.780
	curated-trai u88f39c2 2015-10-19 Mbprop.txt: Retrain ... 169/335/430 39.3%/77.9% mrr 0.479 avgtime 3295.355
	curated-trai v88f39c2 2015-10-19 Mbprop.txt: Retrain ... 260/306/430 60.5%/71.2% mrr 0.649 avgtime 3611.334
	large2180-te  88f39c2 2015-10-19 Mbprop.txt: Retrain ... 218/435/694 31.4%/62.7% mrr 0.392 avgtime 4509.625
	large2180-te u88f39c2 2015-10-19 Mbprop.txt: Retrain ... 217/524/694 31.3%/75.5% mrr 0.390 avgtime 4223.223
	large2180-te v88f39c2 2015-10-19 Mbprop.txt: Retrain ... 207/435/694 29.8%/62.7% mrr 0.382 avgtime 4450.021
	large2180-tr  88f39c2 2015-10-19 Mbprop.txt: Retrain ... 729/916/1479 49.3%/61.9% mrr 0.544 avgtime 12199.161
	large2180-tr u88f39c2 2015-10-19 Mbprop.txt: Retrain ... 468/1063/1479 31.6%/71.9% mrr 0.398 avgtime 11243.693
	large2180-tr v88f39c2 2015-10-19 Mbprop.txt: Retrain ... 598/916/1479 40.4%/61.9% mrr 0.480 avgtime 12019.682

Mb model trained on moviesCl --- on moviesC, MRR **0.522**; on WebQuestions, MRR **0.476**;
on curated, not impressive at all:

	moviesC-test  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 118/173/233 50.6%/74.2% mrr 0.577 avgtime 876.665
	moviesC-test u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 119/184/233 51.1%/79.0% mrr 0.573 avgtime 739.296
	moviesC-test v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 121/173/233 51.9%/74.2% mrr 0.585 avgtime 819.947
	moviesC-trai  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 379/438/542 69.9%/80.8% mrr 0.742 avgtime 1829.013
	moviesC-trai u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 290/444/542 53.5%/81.9% mrr 0.619 avgtime 1466.149
	moviesC-trai v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 347/438/542 64.0%/80.8% mrr 0.700 avgtime 1689.706
	wq-test-ovt-  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 863/1393/2032 42.5%/68.6% mrr 0.502 avgtime 5812.585
	wq-test-ovt- u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 795/1538/2032 39.1%/75.7% mrr 0.476 avgtime 5122.649
	wq-test-ovt- v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 857/1393/2032 42.2%/68.6% mrr 0.499 avgtime 5606.749
	wq-train-ovt  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 1906/2773/3778 50.4%/73.4% mrr 0.582 avgtime 17218.725
	wq-train-ovt u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 1689/2968/3778 44.7%/78.6% mrr 0.531 avgtime 15051.915
	wq-train-ovt v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 1839/2773/3778 48.7%/73.4% mrr 0.566 avgtime 16566.801
	curated-test  9e8f474 2015-10-18 AnswerScoreDecisionF... 141/272/430 32.8%/63.3% mrr 0.411 avgtime 3436.046
	curated-test u9e8f474 2015-10-18 AnswerScoreDecisionF... 127/335/430 29.5%/77.9% mrr 0.388 avgtime 3161.852
	curated-test v9e8f474 2015-10-18 AnswerScoreDecisionF... 140/272/430 32.6%/63.3% mrr 0.412 avgtime 3362.405
	curated-trai  c8136f5 2015-10-18 Mbprop.txt: Retrain ... 288/307/430 67.0%/71.4% mrr 0.689 avgtime 4799.590
	curated-trai uc8136f5 2015-10-18 Mbprop.txt: Retrain ... 170/335/430 39.5%/77.9% mrr 0.486 avgtime 4370.729
	curated-trai vc8136f5 2015-10-18 Mbprop.txt: Retrain ... 259/307/430 60.2%/71.4% mrr 0.650 avgtime 4684.416
	large2180-te  c8136f5 2015-10-18 Mbprop.txt: Retrain ... 215/434/694 31.0%/62.5% mrr 0.393 avgtime 6972.167
	large2180-te uc8136f5 2015-10-18 Mbprop.txt: Retrain ... 215/524/694 31.0%/75.5% mrr 0.390 avgtime 6646.471
	large2180-te vc8136f5 2015-10-18 Mbprop.txt: Retrain ... 214/434/694 30.8%/62.5% mrr 0.390 avgtime 6884.978
	large2180-tr  c8136f5 2015-10-18 Mbprop.txt: Retrain ... 709/917/1479 47.9%/62.0% mrr 0.537 avgtime 14566.037
	large2180-tr uc8136f5 2015-10-18 Mbprop.txt: Retrain ... 461/1063/1479 31.2%/71.9% mrr 0.393 avgtime 13588.291
	large2180-tr vc8136f5 2015-10-18 Mbprop.txt: Retrain ... 588/917/1479 39.8%/62.0% mrr 0.475 avgtime 14322.866

Mb model trained on wq --- on moviesC, MRR **0.563**; on WebQuestions, MRR **0.478**
(so about the same as when training on moviesC!):

	moviesC-test  16485f4 2015-10-18 Mbprop.txt: Retrain ... 114/173/233 48.9%/74.2% mrr 0.564 avgtime 807.582
	moviesC-test u16485f4 2015-10-18 Mbprop.txt: Retrain ... 116/184/233 49.8%/79.0% mrr 0.563 avgtime 710.788
	moviesC-test v16485f4 2015-10-18 Mbprop.txt: Retrain ... 115/173/233 49.4%/74.2% mrr 0.565 avgtime 771.127
	moviesC-trai  16485f4 2015-10-18 Mbprop.txt: Retrain ... 370/435/542 68.3%/80.3% mrr 0.732 avgtime 1780.481
	moviesC-trai u16485f4 2015-10-18 Mbprop.txt: Retrain ... 287/444/542 53.0%/81.9% mrr 0.613 avgtime 1510.606
	moviesC-trai v16485f4 2015-10-18 Mbprop.txt: Retrain ... 332/435/542 61.3%/80.3% mrr 0.683 avgtime 1680.832
	wq-test-ovt-  16485f4 2015-10-18 Mbprop.txt: Retrain ... 860/1404/2032 42.3%/69.1% mrr 0.502 avgtime 5616.073
	wq-test-ovt- u16485f4 2015-10-18 Mbprop.txt: Retrain ... 800/1538/2032 39.4%/75.7% mrr 0.478 avgtime 5054.244
	wq-test-ovt- v16485f4 2015-10-18 Mbprop.txt: Retrain ... 869/1404/2032 42.8%/69.1% mrr 0.503 avgtime 5469.590
	wq-train-ovt  16485f4 2015-10-18 Mbprop.txt: Retrain ... 1900/2774/3778 50.3%/73.4% mrr 0.582 avgtime 15660.163
	wq-train-ovt u16485f4 2015-10-18 Mbprop.txt: Retrain ... 1664/2968/3778 44.0%/78.6% mrr 0.527 avgtime 13910.566
	wq-train-ovt v16485f4 2015-10-18 Mbprop.txt: Retrain ... 1839/2774/3778 48.7%/73.4% mrr 0.566 avgtime 15178.427

**Merged**

### v1.2 Fbpath Experiments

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

Master baseline retrained on entity linking data instead of original key gold standard
(no branching):

	moviesC-test  2f815ed 2015-10-13 Merge branch 'd/movi... 98/161/233 42.1%/69.1% mrr 0.487 avgtime 497.351
	moviesC-test u2f815ed 2015-10-13 Merge branch 'd/movi... 101/176/233 43.3%/75.5% mrr 0.504 avgtime 359.551
	moviesC-test v2f815ed 2015-10-13 Merge branch 'd/movi... 101/161/233 43.3%/69.1% mrr 0.501 avgtime 442.481
	moviesC-trai  2f815ed 2015-10-13 Merge branch 'd/movi... 322/398/542 59.4%/73.4% mrr 0.648 avgtime 1180.531
	moviesC-trai u2f815ed 2015-10-13 Merge branch 'd/movi... 258/406/542 47.6%/74.9% mrr 0.557 avgtime 854.945
	moviesC-trai v2f815ed 2015-10-13 Merge branch 'd/movi... 290/398/542 53.5%/73.4% mrr 0.607 avgtime 1051.068
	wq-test-ovt-  2f815ed 2015-10-13 Merge branch 'd/movi... 768/1283/2032 37.8%/63.1% mrr 0.451 avgtime 2828.491
	wq-test-ovt- u2f815ed 2015-10-13 Merge branch 'd/movi... 727/1399/2032 35.8%/68.8% mrr 0.437 avgtime 2276.505
	wq-test-ovt- v2f815ed 2015-10-13 Merge branch 'd/movi... 761/1283/2032 37.5%/63.1% mrr 0.450 avgtime 2633.361
	wq-train-ovt  2f815ed 2015-10-13 Merge branch 'd/movi... 1760/2595/3778 46.6%/68.7% mrr 0.540 avgtime 10442.763
	wq-train-ovt u2f815ed 2015-10-13 Merge branch 'd/movi... 1597/2739/3778 42.3%/72.5% mrr 0.499 avgtime 8684.438
	wq-train-ovt v2f815ed 2015-10-13 Merge branch 'd/movi... 1689/2595/3778 44.7%/68.7% mrr 0.524 avgtime 9839.874

(so we are slightly worse off, but not much; we'll fix this again later)

With branching enabled:

	moviesC-test  05fd8c9 2015-10-13 Merge branch 'f/bran... 94/164/233 40.3%/70.4% mrr 0.488 avgtime 600.736
	moviesC-test u05fd8c9 2015-10-13 Merge branch 'f/bran... 102/176/233 43.8%/75.5% mrr 0.503 avgtime 496.980
	moviesC-test v05fd8c9 2015-10-13 Merge branch 'f/bran... 98/164/233 42.1%/70.4% mrr 0.497 avgtime 556.811
	moviesC-trai  05fd8c9 2015-10-13 Merge branch 'f/bran... 325/399/542 60.0%/73.6% mrr 0.653 avgtime 1148.128
	moviesC-trai u05fd8c9 2015-10-13 Merge branch 'f/bran... 253/405/542 46.7%/74.7% mrr 0.549 avgtime 886.998
	moviesC-trai v05fd8c9 2015-10-13 Merge branch 'f/bran... 293/399/542 54.1%/73.6% mrr 0.612 avgtime 1039.303
	wq-test-ovt-  05fd8c9 2015-10-13 Merge branch 'f/bran... 762/1276/2032 37.5%/62.8% mrr 0.448 avgtime 3071.066
	wq-test-ovt- u05fd8c9 2015-10-13 Merge branch 'f/bran... 725/1396/2032 35.7%/68.7% mrr 0.436 avgtime 2516.684
	wq-test-ovt- v05fd8c9 2015-10-13 Merge branch 'f/bran... 751/1276/2032 37.0%/62.8% mrr 0.444 avgtime 2854.658
	wq-train-ovt  05fd8c9 2015-10-13 Merge branch 'f/bran... 1778/2579/3778 47.1%/68.3% mrr 0.542 avgtime 9641.624
	wq-train-ovt u05fd8c9 2015-10-13 Merge branch 'f/bran... 1603/2737/3778 42.4%/72.4% mrr 0.499 avgtime 8174.906
	wq-train-ovt v05fd8c9 2015-10-13 Merge branch 'f/bran... 1701/2579/3778 45.0%/68.3% mrr 0.524 avgtime 9083.129

wow much improvement... we'll have to look into this

Adding an AF to denote branched paths origin is not helpful either:

	moviesC-test  c7694f4 2015-10-13 Merge branch 'f/bran... 97/164/233 41.6%/70.4% mrr 0.494 avgtime 442.326
	moviesC-test uc7694f4 2015-10-13 Merge branch 'f/bran... 100/176/233 42.9%/75.5% mrr 0.501 avgtime 313.034
	moviesC-test vc7694f4 2015-10-13 Merge branch 'f/bran... 99/164/233 42.5%/70.4% mrr 0.503 avgtime 386.355
	moviesC-trai  c7694f4 2015-10-13 Merge branch 'f/bran... 327/397/542 60.3%/73.2% mrr 0.654 avgtime 1209.263
	moviesC-trai uc7694f4 2015-10-13 Merge branch 'f/bran... 248/404/542 45.8%/74.5% mrr 0.544 avgtime 891.545
	moviesC-trai vc7694f4 2015-10-13 Merge branch 'f/bran... 289/397/542 53.3%/73.2% mrr 0.605 avgtime 1080.002

What *is* helpful is adding a substring label match as an alternative to precise mid match:

	moviesC-test  e30c190 2015-10-14 Merge branch 'f/bran... 108/166/233 46.4%/71.2% mrr 0.531 avgtime 699.670
	moviesC-test ue30c190 2015-10-14 Merge branch 'f/bran... 109/179/233 46.8%/76.8% mrr 0.540 avgtime 560.314
	moviesC-test ve30c190 2015-10-14 Merge branch 'f/bran... 111/166/233 47.6%/71.2% mrr 0.542 avgtime 644.027
	moviesC-trai  e30c190 2015-10-14 Merge branch 'f/bran... 345/409/542 63.7%/75.5% mrr 0.681 avgtime 1939.033
	moviesC-trai ue30c190 2015-10-14 Merge branch 'f/bran... 263/420/542 48.5%/77.5% mrr 0.568 avgtime 1594.000
	moviesC-trai ve30c190 2015-10-14 Merge branch 'f/bran... 306/409/542 56.5%/75.5% mrr 0.630 avgtime 1805.225

A series of tweaks ('sv=', sv lemmas, including freebaseKeys in concepts) is a regression, though:

	moviesC-test  cc2525e 2015-10-15 Merge branch 'd/movi... 114/167/233 48.9%/71.7% mrr 0.551 avgtime 629.644  
	moviesC-test ucc2525e 2015-10-15 Merge branch 'd/movi... 98/179/233 42.1%/76.8% mrr 0.503 avgtime 492.429
	moviesC-test vcc2525e 2015-10-15 Merge branch 'd/movi... 109/167/233 46.8%/71.7% mrr 0.538 avgtime 573.378
	moviesC-trai  cc2525e 2015-10-15 Merge branch 'd/movi... 342/409/542 63.1%/75.5% mrr 0.677 avgtime 2371.658
	moviesC-trai ucc2525e 2015-10-15 Merge branch 'd/movi... 249/417/542 45.9%/76.9% mrr 0.549 avgtime 1707.177
	moviesC-trai vcc2525e 2015-10-15 Merge branch 'd/movi... 310/409/542 57.2%/75.5% mrr 0.635 avgtime 2238.887

On top of that, blending substring label and mid witness matches distinction in paths gives a gain again:

	moviesC-test  f2bd7ea 2015-10-15 Merge remote-trackin... 120/169/233 51.5%/72.5% mrr 0.566 avgtime 557.040
	moviesC-test uf2bd7ea 2015-10-15 Merge remote-trackin... 108/179/233 46.4%/76.8% mrr 0.536 avgtime 415.805
	moviesC-test vf2bd7ea 2015-10-15 Merge remote-trackin... 117/169/233 50.2%/72.5% mrr 0.561 avgtime 500.180
	moviesC-trai  f2bd7ea 2015-10-15 Merge remote-trackin... 345/413/542 63.7%/76.2% mrr 0.684 avgtime 18331.533
	moviesC-trai uf2bd7ea 2015-10-15 Merge remote-trackin... 255/417/542 47.0%/76.9% mrr 0.558 avgtime 1574.822
	moviesC-trai vf2bd7ea 2015-10-15 Merge remote-trackin... 301/413/542 55.5%/76.2% mrr 0.625 avgtime 18199.613

Seems like sv lemmas is the troublesome part - switching back to the surface form, we get:

	moviesC-test  ba19554 2015-10-15 .... 116/170/233 49.8%/73.0% mrr 0.564 avgtime 569.032
	moviesC-test uba19554 2015-10-15 .... 111/179/233 47.6%/76.8% mrr 0.549 avgtime 430.559
	moviesC-test vba19554 2015-10-15 .... 114/170/233 48.9%/73.0% mrr 0.558 avgtime 513.425
	moviesC-trai  ba19554 2015-10-15 .... 355/414/542 65.5%/76.4% mrr 0.697 avgtime 2473.663
	moviesC-trai uba19554 2015-10-15 .... 267/418/542 49.3%/77.1% mrr 0.567 avgtime 1780.444
	moviesC-trai vba19554 2015-10-15 .... 316/414/542 58.3%/76.4% mrr 0.644 avgtime 2338.498

Having both sv surface and lemma forms seems like an okay compromise:

	moviesC-test  77557f9 2015-10-15 Merge branch 'd/movi... 111/166/233 47.6%/71.2% mrr 0.540 avgtime 558.860
	moviesC-test u77557f9 2015-10-15 Merge branch 'd/movi... 108/179/233 46.4%/76.8% mrr 0.537 avgtime 420.908
	moviesC-test v77557f9 2015-10-15 Merge branch 'd/movi... 111/166/233 47.6%/71.2% mrr 0.543 avgtime 503.856
	moviesC-trai  77557f9 2015-10-15 Merge branch 'd/movi... 350/413/542 64.6%/76.2% mrr 0.689 avgtime 2313.882
	moviesC-trai u77557f9 2015-10-15 Merge branch 'd/movi... 263/420/542 48.5%/77.5% mrr 0.570 avgtime 1649.458
	moviesC-trai v77557f9 2015-10-15 Merge branch 'd/movi... 297/413/542 54.8%/76.2% mrr 0.620 avgtime 2183.519

Relative to e30c190, n-gram matching (f/ngram-fbpath) improves AP recall but tends to overfit
(but it also has a bug - many concepts appear twice!):

	moviesC-test  3ec3e57 2015-10-15 DBpediaTitles: Also ... 111/174/233 47.6%/74.7% mrr 0.555 avgtime 1168.290
	moviesC-test u3ec3e57 2015-10-15 DBpediaTitles: Also ... 104/184/233 44.6%/79.0% mrr 0.528 avgtime 1066.482
	moviesC-test v3ec3e57 2015-10-15 DBpediaTitles: Also ... 108/174/233 46.4%/74.7% mrr 0.548 avgtime 1131.598
	moviesC-trai  3ec3e57 2015-10-15 DBpediaTitles: Also ... 374/440/542 69.0%/81.2% mrr 0.735 avgtime 2627.041
	moviesC-trai u3ec3e57 2015-10-15 DBpediaTitles: Also ... 280/450/542 51.7%/83.0% mrr 0.602 avgtime 2340.940
	moviesC-trai v3ec3e57 2015-10-15 DBpediaTitles: Also ... 334/440/542 61.6%/81.2% mrr 0.685 avgtime 2526.941

With the bugfix and relative to 77557f9, we have a clear gain:

	moviesC-test  91aae7e 2015-10-15 Merge branch 'd/movi... 115/174/233 49.4%/74.7% mrr 0.562 avgtime 638.154
	moviesC-test u91aae7e 2015-10-15 Merge branch 'd/movi... 109/183/233 46.8%/78.5% mrr 0.546 avgtime 498.559
	moviesC-test v91aae7e 2015-10-15 Merge branch 'd/movi... 114/174/233 48.9%/74.7% mrr 0.558 avgtime 582.849
	moviesC-trai  91aae7e 2015-10-15 Merge branch 'd/movi... 354/437/542 65.3%/80.6% mrr 0.716 avgtime 2502.377
	moviesC-trai u91aae7e 2015-10-15 Merge branch 'd/movi... 284/444/542 52.4%/81.9% mrr 0.609 avgtime 1811.138
	moviesC-trai v91aae7e 2015-10-15 Merge branch 'd/movi... 322/437/542 59.4%/80.6% mrr 0.671 avgtime 2365.744

Another improvement (precision, but also speed and memory!) is upper bound to total number of properties
fetched for specific fbpaths (400).  This is the **final fbpath version**.  Huge improvement for moviesC
(**MRR 0.562**), a slight step backwards for large2180 but we don't care that much right now.

	moviesC-test  ed5d854 2015-10-16 Merge branch 'd/movi... 117/174/233 50.2%/74.7% mrr 0.563 avgtime 917.791
	moviesC-test ued5d854 2015-10-16 Merge branch 'd/movi... 114/184/233 48.9%/79.0% mrr 0.562 avgtime 806.957
	moviesC-test ved5d854 2015-10-16 Merge branch 'd/movi... 118/174/233 50.6%/74.7% mrr 0.570 avgtime 872.536
	moviesC-trai  ed5d854 2015-10-16 Merge branch 'd/movi... 377/439/542 69.6%/81.0% mrr 0.739 avgtime 1879.071
	moviesC-trai ued5d854 2015-10-16 Merge branch 'd/movi... 285/444/542 52.6%/81.9% mrr 0.607 avgtime 1589.188
	moviesC-trai ved5d854 2015-10-16 Merge branch 'd/movi... 327/439/542 60.3%/81.0% mrr 0.678 avgtime 1766.049
	large2180-te  0996891 2015-10-15 FreebaseOntology: PR... 216/432/694 31.1%/62.2% mrr 0.395 avgtime 4459.942
	large2180-te u0996891 2015-10-15 FreebaseOntology: PR... 208/524/694 30.0%/75.5% mrr 0.382 avgtime 4093.394
	large2180-te v0996891 2015-10-15 FreebaseOntology: PR... 216/432/694 31.1%/62.2% mrr 0.391 avgtime 4367.245
	large2180-tr  0996891 2015-10-15 FreebaseOntology: PR... 709/924/1479 47.9%/62.5% mrr 0.538 avgtime 11800.529
	large2180-tr u0996891 2015-10-15 FreebaseOntology: PR... 465/1063/1479 31.4%/71.9% mrr 0.396 avgtime 10655.322
	large2180-tr v0996891 2015-10-15 FreebaseOntology: PR... 602/924/1479 40.7%/62.5% mrr 0.483 avgtime 11546.237

**Merged**


### Concept Classifier Experiments

f/labels-classify branch to improve entity linking performance.
Currently:

	moviesC-test  ab04e7d 2015-10-02 CluesToConcepts Labe... 101/165/233 43.3%/70.8% mrr 0.511 avgtime 435.469
	moviesC-test uab04e7d 2015-10-02 CluesToConcepts Labe... 100/175/233 42.9%/75.1% mrr 0.510 avgtime 306.597
	moviesC-test vab04e7d 2015-10-02 CluesToConcepts Labe... 101/165/233 43.3%/70.8% mrr 0.512 avgtime 380.044
	moviesC-trai  ab04e7d 2015-10-02 CluesToConcepts Labe... 328/400/542 60.5%/73.8% mrr 0.657 avgtime 1133.952
	moviesC-trai uab04e7d 2015-10-02 CluesToConcepts Labe... 250/406/542 46.1%/74.9% mrr 0.547 avgtime 812.428
	moviesC-trai vab04e7d 2015-10-02 CluesToConcepts Labe... 292/400/542 53.9%/73.8% mrr 0.613 avgtime 1003.900
	curated-test  1f0b793 2015-10-08 Merge branch 'f/labe... 153/282/430 35.6%/65.6% mrr 0.433 avgtime 2456.937
	curated-test u1f0b793 2015-10-08 Merge branch 'f/labe... 147/333/430 34.2%/77.4% mrr 0.433 avgtime 2226.956
	curated-test v1f0b793 2015-10-08 Merge branch 'f/labe... 153/282/430 35.6%/65.6% mrr 0.434 avgtime 2387.664
	curated-trai  1f0b793 2015-10-08 Merge branch 'f/labe... 294/305/430 68.4%/70.9% mrr 0.694 avgtime 3316.498
	curated-trai u1f0b793 2015-10-08 Merge branch 'f/labe... 173/334/430 40.2%/77.7% mrr 0.493 avgtime 2951.546
	curated-trai v1f0b793 2015-10-08 Merge branch 'f/labe... 253/305/430 58.8%/70.9% mrr 0.641 avgtime 3206.849

Baseline (v1.2 + some bugfixes) for this was:

	moviesC-test  fb0865b 2015-10-07 Merge branch 'master... 105/165/233 45.1%/70.8% mrr 0.520 avgtime 590.383
	moviesC-test ufb0865b 2015-10-07 Merge branch 'master... 98/176/233 42.1%/75.5% mrr 0.500 avgtime 451.362
	moviesC-test vfb0865b 2015-10-07 Merge branch 'master... 107/165/233 45.9%/70.8% mrr 0.525 avgtime 535.190
	moviesC-trai  fb0865b 2015-10-07 Merge branch 'master... 316/389/542 58.3%/71.8% mrr 0.634 avgtime 1565.001
	moviesC-trai ufb0865b 2015-10-07 Merge branch 'master... 243/399/542 44.8%/73.6% mrr 0.524 avgtime 1218.373
	moviesC-trai vfb0865b 2015-10-07 Merge branch 'master... 286/389/542 52.8%/71.8% mrr 0.594 avgtime 1438.145
	wq-test-ovt-  ef7b591 2015-10-08 AnswerScoreDecisionF... 737/1237/2032 36.3%/60.9% mrr 0.436 avgtime 4360.088
	wq-test-ovt- uef7b591 2015-10-08 AnswerScoreDecisionF... 695/1349/2032 34.2%/66.4% mrr 0.418 avgtime 3781.112
	wq-test-ovt- vef7b591 2015-10-08 AnswerScoreDecisionF... 742/1237/2032 36.5%/60.9% mrr 0.437 avgtime 4148.053
	wq-train-ovt  4fb633b 2015-10-08 .... 1677/2449/3778 44.4%/64.8% mrr 0.512 avgtime 13400.522
	wq-train-ovt u4fb633b 2015-10-08 .... 1500/2616/3778 39.7%/69.2% mrr 0.471 avgtime 11812.501
	wq-train-ovt v4fb633b 2015-10-08 .... 1624/2449/3778 43.0%/64.8% mrr 0.499 avgtime 12872.868
	curated-test  542b74d 2015-10-07 Merge branch 'master... 139/287/430 32.3%/66.7% mrr 0.412 avgtime 2506.641
	curated-test u542b74d 2015-10-07 Merge branch 'master... 148/332/430 34.4%/77.2% mrr 0.429 avgtime 2265.224
	curated-test v542b74d 2015-10-07 Merge branch 'master... 137/287/430 31.9%/66.7% mrr 0.417 avgtime 2434.493
	curated-trai  542b74d 2015-10-07 Merge branch 'master... 291/303/430 67.7%/70.5% mrr 0.689 avgtime 3183.894
	curated-trai u542b74d 2015-10-07 Merge branch 'master... 181/332/430 42.1%/77.2% mrr 0.505 avgtime 2799.096
	curated-trai v542b74d 2015-10-07 Merge branch 'master... 253/303/430 58.8%/70.5% mrr 0.639 avgtime 3072.476

For more experiments, see [[Entity-Linking]].

**Merged**


### moviesD Dataset

Later, we tried moviesD dataset:

	moviesC-test  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 118/173/233 50.6%/74.2% mrr 0.577 avgtime 876.665
	moviesC-test u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 119/184/233 51.1%/79.0% mrr 0.573 avgtime 739.296
	moviesC-test v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 121/173/233 51.9%/74.2% mrr 0.585 avgtime 819.947
	moviesC-trai  6eadf12 2015-10-18 Mbprop.txt: Retrain ... 379/438/542 69.9%/80.8% mrr 0.742 avgtime 1829.013
	moviesC-trai u6eadf12 2015-10-18 Mbprop.txt: Retrain ... 290/444/542 53.5%/81.9% mrr 0.619 avgtime 1466.149
	moviesC-trai v6eadf12 2015-10-18 Mbprop.txt: Retrain ... 347/438/542 64.0%/80.8% mrr 0.700 avgtime 1689.706
	moviesD-test  0fecb05 2015-10-19 Merge remote-trackin... 127/186/260 48.8%/71.5% mrr 0.553 avgtime 841.682
	moviesD-test u0fecb05 2015-10-19 Merge remote-trackin... 126/199/260 48.5%/76.5% mrr 0.546 avgtime 692.311
	moviesD-test v0fecb05 2015-10-19 Merge remote-trackin... 129/186/260 49.6%/71.5% mrr 0.559 avgtime 782.316

Retraining answer scoring on moviesD:

	moviesD-test  6c13b62 2015-10-19 +moviesD dataset... 127/190/260 48.8%/73.1% mrr 0.551 avgtime 630.581
	moviesD-test u6c13b62 2015-10-19 +moviesD dataset... 117/199/260 45.0%/76.5% mrr 0.531 avgtime 482.417
	moviesD-test v6c13b62 2015-10-19 +moviesD dataset... 124/190/260 47.7%/73.1% mrr 0.547 avgtime 571.359
	moviesD-trai  6c13b62 2015-10-19 +moviesD dataset... 425/485/624 68.1%/77.7% mrr 0.719 avgtime 2140.000
	moviesD-trai u6c13b62 2015-10-19 +moviesD dataset... 322/492/624 51.6%/78.8% mrr 0.595 avgtime 1735.939
	moviesD-trai v6c13b62 2015-10-19 +moviesD dataset... 364/485/624 58.3%/77.7% mrr 0.658 avgtime 1984.069

However, retraining fbpath from moviesC to moviesD, we get:

	moviesD-test  6b17784 2015-10-20 FBPathLogistic: Retr... 125/188/260 48.1%/72.3% mrr 0.549 avgtime 637.431
	moviesD-test u6b17784 2015-10-20 FBPathLogistic: Retr... 116/199/260 44.6%/76.5% mrr 0.523 avgtime 491.086
	moviesD-test v6b17784 2015-10-20 FBPathLogistic: Retr... 124/188/260 47.7%/72.3% mrr 0.545 avgtime 578.909
	moviesD-trai  6b17784 2015-10-20 FBPathLogistic: Retr... 429/489/624 68.8%/78.4% mrr 0.723 avgtime 1786.007
	moviesD-trai u6b17784 2015-10-20 FBPathLogistic: Retr... 335/498/624 53.7%/79.8% mrr 0.614 avgtime 1383.345
	moviesD-trai v6b17784 2015-10-20 FBPathLogistic: Retr... 385/489/624 61.7%/78.4% mrr 0.678 avgtime 1633.547

Informal investigation suggests a lot of noise - changes in order
with less obvious but still technically answer coming first now
for whatever reason.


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
