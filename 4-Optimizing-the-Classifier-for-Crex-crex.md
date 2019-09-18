If you have evaluated your Classifier and you would like to find ways to improve it, there are numerous options to do this. We cannot even give a representative sample of all of these options, but we will give some ways that we tried for our specific example dataset on the nocturnal bird species _Crex crex_.

* adjust subSampling parameter setting

* add more training data

* group species to classes, so the Classifier has less classes to identify

* add more classes for the Classifier to identify

As noted in the WIKI subpage on Comparing performance of classifiers, we use ROC curves and AUC for comparison of our different Classifiers. We present here the evolution from our first _Crex crex_ Classifier to the final Classifier that we plan to apply to our whole very large dataset (400GB of WAV file data).



We used ROC curves and AUC to evaluate the different Classifiers:

![Performance comparison of seven Clasifiers for Crex crex tested on the same test WAV files set (N=100)](https://user-images.githubusercontent.com/14326464/65145108-0554ec80-da19-11e9-9415-d6de12997be0.png)

| CLASSIFIER | AUC | no. of classes | no. of Crex DSEs | subSamp | Classes included |
| --- | --- | --- | --- | --- | --- |   
| 1 black | 73.8 % | 19 | 1421 | 11 | GND |    
| 2 green | 78.5 % | 20 | 6717 | 3 | VCC |  
| 3 blue | 78.4 % | 20 | 6717 | 5 | CLK | 
| 4 red | 84.5 % | 26 | 8044 | 5 | WS | 
| 5 darkgreen | 81.9 % | 20 | 8044 | 5 | -- | 
| 6 purple | 80.5 % |  7 | 8044 | 5 | SD | 
| 7 orange | 84.4 % | 34 | 8044 | 5 | L/R | 

Black: 1.) "ClassifEspFrance2019-09-10.learner", initial model, 100 training files, 19 classes, subSampling = 11

Green: 2.) "ClassifEspFrance2019-09-14.learner", 320 training files, 20 classes, subSampling = 3

Blue: 3.) "ClassifEspFrance2019-09-16.learner", same training data as Blue, 20 classes, subSampling = 5

Red: 4.) “ClassifEspFrance2019-09-17.learner”, 420 training files, 26 classes, added ID classes: Alaarv, rain, wind, Embcit

Darkgreen: 5.)  “ClassifEspFrance2019-09-17no_5.learner”, same training as 4.), include only classes with more than 1000 DSEs, 20 classes, all mammals in mamm

Purple: 6.) “ClassifEspFrance2019-09-17_no6.learner”, same training as 4.), only 7 classes: mamm, piaf, noise, Crex, Embcit, Locnae, Alaarv

Orange: 7.) “ClassifEspFrance2019-09-17no_7.learner”, same training as 4.), include all classes with more than 250 DSEs, 34 classes





