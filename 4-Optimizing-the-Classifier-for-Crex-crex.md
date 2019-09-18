If you have evaluated your Classifier and you would like to find ways to improve it, there are numerous options to do this. We cannot even give a representative sample of all of these options, but we will give some ways that we tried for our specific example dataset on the nocturnal bird species _Crex crex_.

* adjust subSampling parameter setting: lower values put more emphasis on our _Crex crex_ training data, so from the first model using 11, we went to 3 for the second, and 5 for the third and following models 

* add more training data: we added more training data to account for difficult situations with low signal level, loud noise, and loud vocalisations in order to widen the spectrum of different soundscape situations where Crex crex could occur

* group species to classes (to be specified in the 2nd column of the SpeciesList.csv file), so the Classifier has less classes to identify: the 6th model takes this to an extreme: all birds were lumped into the piaf class, except for "Alaarv", "Locnae", and "Embcit" (which tended to be misidentified as _Crex crex_ in previous models) and all mammals were grouped into class "mamm" and all noise events (wind, rain etc.) to "noise" class 

* add more classes for the Classifier to identify (to be specified in the 2nd column of the SpeciesList.csv file): we took two different approaches here: 1st, looking at the number of detected sound events labelled (DSE) for each ID class and taking only the classes with number of DSEs exceeding a certain threshold (eg. 1000, or 250); 2nd to look for species in separate classes that sound similar to _Crex crex_ or vocalise in the same range: for example Alauda arvensis "Alaarv", Locustella naevia "Locnae", Caprimulgus europaeus "Capeur", "wind", "rain" etc.

So, basically, this is an interesting, iterative process of building new Classifiers (using scripts: write_tabase3HF.R and buildClassif_HF.R) and applying these newly built Classifiers to a test data set (using scripts: Ta_Tc.R). We used a dataset with 100 randomly chosen WAV files from the big bunch of recordings we had, ensuring that the chosen WAV files were NOT previously used to train the Classifier AND every new model was tested on these SAME 100 files.

As noted in the WIKI subpage on Comparing performance of classifiers, we use ROC curves and AUC for comparison of our different Classifiers. We present here the evolution from our first _Crex crex_ Classifier to the final Classifier that we plan to apply to our whole very large dataset (400GB of WAV file data).

We used ROC curves and AUC to evaluate the different Classifiers:

![Performance comparison of seven Clasifiers for Crex crex tested on the same test WAV files set (N=100)](https://user-images.githubusercontent.com/14326464/65145108-0554ec80-da19-11e9-9415-d6de12997be0.png)

| CLASSIFIER | AUC | no. of classes | no. of Crex DSEs | subSamp | Classes included |
| --- | --- | --- | --- | --- | --- |   
| 1 black | 73.8% | 19 | 1421 | 11 | amph Bostau Capcap Cerela chirp Crecre mamm noise Nyclei Nycnoc Oviari piaf Pippip Pippyg plane Ratnor Tetvir Vulvul wings |    
| 2 green | 78.5% | 20 | 6717 | 3 | same as 1 plus Pleaur |  
| 3 blue | 78.4% | 20 | 6717 | 5 | same as 2 | 
| 4 red | 84.5% | 26 | 8044 | 5 | Alaarv amph Bostau Capcap Cerela chirp Crecre Embcit Loclus Locnae mamm noise Nyclei Nycnoc Oviari piaf Pippip Pippyg plane Pleaur rain Ratnor Tetvir Vulvul wind wings | 
| 5 darkgreen | 81.9% | 20 | 8044 | 5 | Alaarv amph bat Cerela Crecre Embcit Erirub Locnae Lusmeg mamm noise piaf rain Scorus Sylatr Tetvir Trotro Turmer Turphi wind | 
| 6 purple | 80.5% |  7 | 8044 | 5 | Alaarv Crecre Embcit Locnae mamm noise piaf | 
| 7 orange | 84.4% | 34 | 8044 | 5 | Acrsci Alaarv Ansbra Antpra Anttri Canfam Capeur Cetcet Chlchl Chrrid Corfru Crecre elec Embcit Erirub Homsap Locnae Lusmeg mamm noise Phycol Physib Phytro piaf Picpic rain Scorus Sylatr Tetvir Trotro Turmer Turphi Turvis wind | 

More potential improvements could be:

* increase the time resolution of TADARIDA: the time- and frequency resolution of a discrete Fast Fourier Transform (FFT) are dependent on the FFT size and are inversely correlated with each other. TADARIDA uses a fixed FFT size and has a time resolution of about 2.5ms with recordings at a sample rate of 48ksps. This resolution -however- could be too small to distinguish certain types of vocalisations properly (eg. warblers vs. Crex vs. ). One could try to change the sample rate in the WAV file header to a 5x / 10x lower sample rate and redo the analysis again to have higher time resolution. At the same time, the caveat would be a loss in frequency resolution of the same dimension . . .  

* use a more balanced set of WAV files for other low frequency vocalisations: the problem here could be that in our RSDB (containing the labelled data) _Locustella naevis_ "Locnae" has more than 218000 DSEs, whereas the next largest category "noise" has 19000 DSEs, whereas our focal species of interest, _Crex crex_ has "only" 8000 DSEs. Maybe a more balanced set of DSEs per class would improve the model!? 
