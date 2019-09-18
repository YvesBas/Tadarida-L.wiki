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
| 1 black | 73.8% | 19 | 1421 | 11 | amph Bostau Capcap Cerela chirp Crecre mamm noise Nyclei Nycnoc Oviari piaf Pippip Pippyg plane Ratnor Tetvir Vulvul wings |    
| 2 green | 78.5% | 20 | 6717 | 3 | same as 1 plus Pleaur |  
| 3 blue | 78.4% | 20 | 6717 | 5 | Alaarv amph Bostau Capcap Cerela chirp Crecre Embcit Loclus Locnae mamm noise Nyclei Nycnoc Oviari piaf Pippip Pippyg plane Pleaur rain Ratnor Tetvir Vulvul wind wings | 
| 4 red | 84.5% | 26 | 8044 | 5 | WS | 
| 5 darkgreen | 81.9% | 20 | 8044 | 5 | -- | 
| 6 purple | 80.5% |  7 | 8044 | 5 | SD | 
| 7 orange | 84.4% | 34 | 8044 | 5 | L/R | 



