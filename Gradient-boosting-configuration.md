As of July 1, we are using logistic regression for scoring candidate answers, but in the f/dectree branch we are experimenting with decision forests trained using sklearn's GradientBoosting algorithm.

### First
Parameters: n_estimators=200,max_depth=2,min_samples_split=10,min_samples_leaf=5,max_features='sqrt',exclude=['\!.*'].pkl

Time: 51

Mean: MRR 0.498

S.D.: MRR 0.021
### Second

Parameters: n_estimators=200,max_leaf_nodes=10,min_samples_split=10,min_samples_leaf=5,max_features='sqrt'.pkl

Time: 35

Mean: MRR 0.522

S.D.: MRR 0.033

### Third
Mean: MRR 0.524

S.D.: MRR 0.037

Time: 49 seconds

Parameters: n_estimators=200,max_depth=4,min_samples_split=20,min_samples_leaf=10,max_features='sqrt'.pkl

### Fourth
Mean: MRR 0.523

S.D.: MRR 0.030

Time 52 seconds

Parameters: n_estimators=200,max_leaf_nodes=15,min_samples_split=10,min_samples_leaf=5,max_features='sqrt'.pkl
