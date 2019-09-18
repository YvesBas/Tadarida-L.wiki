Interpreting the result of a classification can be a complex task. Here we give some examples of analysis steps you can perform on your ID results.

### Checking ID performance of the Classifier you built

For checking ID performance you need manually identified WAV files. In order to cut down the amount of ID work involved, we did the following: 

In our example of _Crex crex_ ID, we applied the Classifier to many thousands of recordings. In order to get a nice representative picture, we wished to manually check the ID result for a representative sample of the automatic IDs. So we wanted to stratify the ID scores (which had a range from 0.0 to 0.81) into 9 classes and then randomly sample 10 WAV files from each class. This results in 90 WAV files which had to be manually checked. These 90 files are then copied to a specified directory for manual checking. An R script "StratifiedSamplingRecordingsCrex.R" was used to perform all these steps.

By sorting the table by ID scores it could be seen that the performance of the Classifier for Crex crex was not as good as we wanted. Group.1 is the name of the WAV file, x is the ID score, ScoreClass is the score class, loudness is 1 for very faint vocalisation and 5 for very loud vocalisation in the WAV file.

![](https://user-images.githubusercontent.com/14326464/64954681-9f386000-d886-11e9-98df-2123444317a6.PNG)

Astonishingly for loud and clear vocalisations the performance was especially bad (many false negatives), whereas for medium sound level the result was surprisingly good (high amount of true positives).

![](https://user-images.githubusercontent.com/14326464/64954682-9fd0f680-d886-11e9-862c-e937b4e902cb.PNG)

Thus it was decided to build a new classifier with more Crex vocalisations in the training set. We took all the randomly chosen recordings from the procedure explained above and additionally added WAV files with loud and clear vocalisations of _Crex crex_ to the training set (173 files). This resulted in a set of 6717 _Crex crex_ training DSEs (1421 DSEs in the 1st model). This training set was used to produce Classifier no. 2. Another important difference in the second Classifier was the fact that the subsampling parametre had been set to 11 in the first Classifier and was set to 3 in the second Classifier. This should increase the weight of the Crex crex training files in the build process in the Random Forest. Then the second Classifier was built using the process explained in the WIKI subpages.

### Comparing the ID results of two (or more) different Classifiers

When the second Classifier was ready, we wanted to compare the two Classifiers. For that purpose we need a data set of WAV files to use as a test for both Classifiers (so both Classifiers are tested with the very SAME set of WAV files). We randomly sampled 100 WAV files from the WAV file data set (which had not been previously used as training data) (using the R-script "StratifiedSamplingRecordingsCrex.R" on the first Classifier). Then we applied the Classifiers to that set of WAV files and wrote the output, ie. the ID scores for the species _Crex crex_ to a csv.-file. Then we added another column for the _Crex crex_ ID scores of the second Classifier. These ID scores of the two different classifiers on the selected 100 WAV files are now the basis for the performance check. 

Receiver operating characteristics (ROC) graphs are useful for organizing classifiers and visualizing their performance. ROC graphs are commonly used in medical decision making, and in recent years have been used increasingly in machine learning (Fawcett 2006). They are based on the confusion matrix containing the real ID result and the predicted ID result based an the ID score for _Crex crex_ and a specified threshold. If we vary this threshold and plot the results of the TRUE Positives against the FALSE Positives, we get the ROC curve. Refer to the excellent introduction by Fawcett (2006) for more detail.

We used the R package pROC for calculating and plotting ROC curves and calculating the area under the curve (AUC) with this package. We provide the R script "ROC_curves_AUC.R" that we used for that purpose.

This picture gives the initial example of comparing the first two Classifiers in terms of their overall performance using ROC curves and the area under these curves (AUC). You can see that there is some improvement in the 2nd model (which has more training data) compared to the 1st model (which also has a higher subSampling parameter than the 2nd model). See the following [WIKI page](https://github.com/YvesBas/Tadarida-L/wiki/4-Optimizing-the-Classifier-for-Crex-crex) for further approaches to optimize the model / Classifier.  
 
![](https://user-images.githubusercontent.com/14326464/65157671-64bef680-da31-11e9-8230-f8f25b41ff41.PNG)

References:

**Fawcett, T (2006)**: An introduction to ROC analysis. Pattern Recognition Letters 27: 861-874. [HERE](https://ccrma.stanford.edu/workshops/mir2009/references/ROCintro.pdf)



 