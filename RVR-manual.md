Relevance vector regression (RVR) is a Bayesian extension of support vector regression (SVR). The function here is RVR with linear kernel implemented by PRoNTo (http://www.mlnl.cs.ucl.ac.uk/pronto/). The results of linear RVR are generally similar to linear SVR, and RVR has no free parameter and is much more faster than SVR (Cui and Gong, 2018, NeuroImage). 

Here we provide functions ```RVR_NFolds_Sort.m```, ```RVR_NFolds_RandomCV.m```, ```RVR_LOOCV.m```, ```RVR_APredictB.m```, and ```CorrFilter_RVR_LOOCV.m```.
#### About usage for the function, see the help within the function for the introduction of each variable. 

## RVR_NFolds_Sort
Codes for N-fold cross validation. We sorted all subjects according to the scores and then split all subjects into N subsets according to the rank (Cui and Gong, 2018, NeuroImage; Cui et al., 2018, Cerebral Cortex). The prediction accuracy is calculated (i.e., Pearson correlation and mean absolute error). 

If ```Weight_Flag``` was set to 1, the function also generates the contribution weight of each feature. All subjects are used to construct a new model, and the absolute values of coefficients of the model are used to quantify the contribution of the features. 

Then, run function ```RVR_NFolds_Sort_Permutation.m``` to generate the random distribution of prediction accuracy to determine whether the acquired accuracies above are significantly higher than by chance. 

## RVR_NFolds_RandomCV
Codes for the repeated random N-fold cross validation. Each time, all subjects are randomly divided into N subsets. ```CVRepeatTimes``` variable defines the repetition time for the N-fold cross validation. I generally use this as a validation of the results of ```RVR_NFolds_Sort```
  
## RVR_LOOCV
Codes for leave-one-out cross validation. Unless the sample size is pretty small, I will not use LOOCV, as it may lead to biased and unstable results ```(Varoquaux, et al., 2017, NeuroImage)```. 

## RVR_APredictB

