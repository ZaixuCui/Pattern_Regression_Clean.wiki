Relevance vector regression (RVR) is a Bayesian extension of support vector regression (SVR). The function here is RVR with linear kernel implemented by PRoNTo (http://www.mlnl.cs.ucl.ac.uk/pronto/). The results of linear RVR are generally similar to linear SVR, and RVR has no free parameter and is much more faster than SVR (Cui and Gong, 2018, NeuroImage). 

Here we provide functions ```RVR_NFolds_Sort.m```, ```RVR_NFolds_RandomCV.m```, ```RVR_LOOCV.m```, ```RVR_APredictB.m```, and .

## RVR_NFolds_Sort
N-fold cross validation was used here. We sorted all subjects according to the scores and then split all subjects into n subsets according to the rank (Cui and Gong, 2018, NeuroImage; Cui et al., 2018, Cerebral Cortex). The prediction accuracy will be calculated (i.e., Pearson correlation and mean absolute error). 

If ```Weight_Flag``` was set to 1, the function also generates the contribution weight of each feature. All subjects will be used to construct a new model, and the absolute values of coefficients of the model are used to quantify the contribution of the features. 

Then, run function ```RVR_NFolds_Sort_Permutation.m``` to generate the random distribution of prediction accuracy to determine whether the acquired accuracies above are significantly higher than by chance. 

## RVR_NFolds_RandomCV
## RVR_LOOCV
## RVR_APredictB