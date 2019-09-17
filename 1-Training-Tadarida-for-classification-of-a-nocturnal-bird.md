This example describes a workflow for the example of [corncrake](https://en.wikipedia.org/wiki/Corn_crake) calls (_Crex crex_):

![Corncrake (_Crex crex_) spectrogram](https://user-images.githubusercontent.com/14326464/64537795-cbe6f780-d31b-11e9-93a7-826ec613afad.png) 

[Corncrake (_Crex crex_) call example](https://github.com/YvesBas/Tadarida-L/files/3590915/Zinnwald_Saxony_WK12_2019_06_21_23_34_24.zip)

### AIMS
* to extract DSEs (detected sound events) and their features from WAV-file training set of _Crex crex_ files [a subset of the WAV files recorded during the project]
* Label the DSEs with "Crecre" or "noise"
* add other labelled data to the reference data base
* use Crex crex labelled data and the other species´ data to build a classifier specifically designed to identify recordings with Crex crex
* Apply the built classifier to the entire sound data set

### DATABASIS FOR THIS EXAMPLE
* Field audio recordings made with [microSoundRecorder hardware and software](https://forum.pjrc.com/threads/52175-Audio-Recording-Logging-to-SD-card-gt-microSoundRecorder?p=208945&viewfull=1#post208945)
* WAV-format, 48ksps sample rate, 50Hz - 22kHz unfiltered audio
* 20 sites in Eastern Germany, Saxony, Osterzgebirge
* each site has been surveyed for at least 5 nights [19:00 to 08:00]
* recordings were made like this: 1 min recording, 1 min recording, 2 min pause 
* in total, about 400Gbytes of WAV file data were produced

### ANALYSIS STEPS
Because of the large amount of WAV files and hence the expected resulting large time required for the analysis, we first used a subsample of the WAV files for feature extraction. We chose only files from those sites where _Crex crex_ was known to occur:

1.) SUBSAMPLES for FEATURE EXTRACTION
* 10 sites [12, 14, 03, 11, 15, 16, AM01, 02, 09, 17]
* only 21st June, 23:00 to 22nd June, 04:00h 2019
* split one-minute-WAV-files into 5-sec files for better and faster treatment with TADARIDA-L
--> [Kaleidoscope Viewer](https://www.wildlifeacoustics.com/products/kaleidoscope-pro) (free version) can be used for fast splitting of the files

_**Settings for Kaleidoscope:**_

![Kaleidoscope settings for splitting files into 5 sec chunks](https://user-images.githubusercontent.com/14326464/64538734-6dbb1400-d31d-11e9-96b9-7f0a92b0a48c.PNG)
 
--> After that you should have successfully splitted your WAV files into 5 second chunks

2.) FEATURE EXTRACTION USING TADARIDA-L

* 18160 files (8.5Gybtes) with 5 seconds length each were treated with TADARIDA-L version 2.1
* Settings: 1x time expansion, 1x time expansion, low frequency mode
* Set "Parallelism" according to the processor power of your computer, default is 4
* Processing this subset of files took about 100 minutes on an i5 6200-U 2.4GHz laptop with 2 kernels and 8GB RAM

3.) LABELLING WITH TADARIDA-L

* about 100 files were chosen (about 10 files from every recorder) and every DSE labelled as "Crecre" or "noise"
* Species: Crecre is abbr. for Crex crex
* Type: terr is territorial call
* Confidence: 3 means low risk of misidentification [sometimes the wav-file had to be played in VLC to ensure proper ID]
* all noise sound events were labeled as "noise", "mec" = mechanical, "3"
* Region is "Germany_Saxony"
* Site: each recorder is defined as a separate site in order to allow the Random Forest algorithm to properly perform bootstrapping

4.) ADDING OTHER PREVIOUSLY LABELLED DATA to the reference data base

In order for the Random Forest algorithm (in Tadarida-C) to work optimally, it is useful to train a Classifier with many different sounds, not only the desired species (_Crex crex_ in this case) and noise events, but also other species. For this purpose, we used already labelled data for other species emitting sound in the audible range. This data was provided by NN and consisted of about 60Gbytes of WAV data. These data were previously treated in the same way as the _Crex crex_ data [detection of sound events with feature extraction and subsequent manual labelling]

A summary of the steps undertaken for compiling the training data for the initial and the following Classifiers is shown in this graph:

 ![Training data handling](https://user-images.githubusercontent.com/14326464/65042131-86987a80-d958-11e9-95ec-3494fcdde3e0.png)

5.) BUILDING THE CLASSIFIER

We start by preparing the input files for the Classifier script:

* VarSel.csv, in this file all the features that we choose to discriminate the species/groups can be selected. In order to produce such a file, open one of your .ta-files and copy the column names into an Excel sheet (transpose them, so that one line corresponds to one feature). Then delete the lines FileName, CallNum, Version, FileDur, SampleRate and save the file as VarSel.csv [format .csv (MS-DOS)]

* SpeciesList.csv, use the file that is on github. It contains many species, also probably those that are not in your dataset. Leave all species in the file and add a species, if you labelled a species in your dataset that is not contained in that file. Save the file as SpeciesList.csv. ATTENTION: this file MUST contain all the species you are interested in. Tadarida will not warn you, if there are .eti-files for species that are not in the SpeciesList.csv file. ATTENTION: if you want specific classifiers for specific species, put their species name (and not the group name) into column B [Nesp]. Column "Nesp" will be used by the following script to specify the category that the Classifier will be able to discriminate. If there is a group name in that column, the corresponding species will be lumped into that category, even if the species has been labelled

* Open the script write_tabase3HF.r

* decide whether you need to reject low frequencies (eg. if you are only interested in bats): then choose  LowFrequencyHighpass = 8 kHz or use a value of your choice for your application. Comment out that line, if you are interested in (low) audio vocalisations

* TODO: put modified "write_tabase3HF.r" on github: VarSel=fread("VarSel.csv",h=F)

* RUN THE SCRIPT: there are two issues to remember:

-> there is the possibility of your computer running out of memory when using large numbers of DSEs. On a laptop i5 with 8GBytes it was not possible to process more than about 300,000 DSEs x 267 features = 80 Mio. data points. The corresponding error message was not helpful in this respect ("Cannot process vector of length xx MB")

-> sometimes it seems that there are "species" appearing in the table(tabase3$Espece) that have zero occurences and are also not in the Species List file. We are aware of that bug and try to find and eliminate it. However, it is a minor bug, as in the next analysis step (Random Forest calculation) the "species" with zero occurences are automatically eliminated.

* After the file "tabase3HF_XXX.csv" has been succesfully written, the last step of the Classifier Building has to be performed:

* open the R script "buildClassif_HF.r"

* TODO: modify file on github: VarSel=fread("VarSel.csv",h=F)
 AND Predictors=tabase4[,5:273] --> hardcoded the features used

* we hardcoded the features that are supposed to be used by the Random Forest Classifier. Use this line of code to show you the range of VarSel being used by the Random Forest and hardcode the range (eg. 5:273) in the script: VarSelnum=match(VarSel$V1,colnames(tabase4)) 

* The iterative loop with the calculation of 50 Random Forests with 10 trees each can take a long time (1.5 hours for 285,000 DSEs and 267 features)

* After the loop has finished, we should have a Classifier file, called something like "ClassifEspFrance2019-09-10"

* Verify that all your focus species are included in the Classifier by using: 

> tabase3=fread(paste0("tabase3HF_",GeoFilter,".csv"))

> table(tabase3$Espece)
  
which will show you the table of the number of all DSEs for each species.

* ClassifEspA$classes shows you the classes inside the classifier

After you verified that everything is right, you can proceed by [APPLYING A CLASSIFIER TO UNKNOWN SOUND FILES](https://github.com/YvesBas/Tadarida-L/wiki/2-Automatic-species-identification-of-calls-in-sound-files-using-an-existing-Classifier-for-a-nocturnal-bird)