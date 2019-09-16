We trained Tadarida with sound files of corncrake (_Crex crex_), noise files and other labelled bird call sound files. So we now have a working Classifier. How to do the training, has been explained [HERE](https://github.com/YvesBas/Tadarida-L/wiki/Training-Tadarida-for-classification-of-a-nocturnal-bird). 

This WIKI page explains how to apply this Classifier to sound files with unknown content.

The classification process (also called automatic identification) requires four steps: 1.) preparing the WAV files, which should be in Mono format and no longer than 5 seconds (larger files can be easily split); 2.) detecting sound events (DSEs) in the unknown WAV files; 3.) extracting features from the detected sound events (stored in .ta-files), 4.) applying the Classifier to the .ta-files. 

For steps 1.), the program Kaleidoscope was used. Steps 2.) and 3.) are performed with the GUI-based program Tadarida-L. Step 4.) was performed with the R-script Ta_Tc.R 

### 1.) preparing the WAV files

* we split the existing one-minute-WAV-files into 5-sec files for better and faster treatment with TADARIDA-L
--> [Kaleidoscope Viewer](https://www.wildlifeacoustics.com/products/kaleidoscope-pro) (free version) can be used for fast splitting of the files. Optimally, you would set your audio field recorder to 5 seconds length per file.

_**Settings for Kaleidoscope:**_

![Kaleidoscope settings for splitting files into 5 sec chunks](https://user-images.githubusercontent.com/14326464/64538734-6dbb1400-d31d-11e9-96b9-7f0a92b0a48c.PNG)
 
--> After that you should have successfully splitted your WAV files into 5 second chunks

### 2.) detecting sound events (DSEs) and 
### 3.) extracting features and storage in .ta-files

* the files (about 40Gbytes) were treated with the GUI-based TADARIDA-L version 2.1
* Settings: 1x time expansion, 1x time expansion, low frequency mode
* Set "Parallelism" according to the processor power of your computer, default is 4
* Processing this subset of files took about 6 hours on a laptop with 8 kernels and 16GB RAM
* After this, you can start with the Classifying process (next step)

### 4.) applying the Classifier

* the Classifier uses two inputs: the .ta-files for each WAV-file to be classified and the Classifier itself (eg. "ClassifEspFrance2019-09-10.learner")

_*Use the R-script "Ta_Tc.R" and set the according paths and parametres as follows:_*

* ensure that the subscripts ClassifC1.R, AggContacts.R and AggNbSp.R are present in the specified directory --> do not mess around in those files and do not set parametres in those files, all parametres are set in the script "Ta_Tc.R"

* if the .ta-files you produced in step 3.) are in different subdirectories, you can uncomment the appropriate script lines and the script will automatically take all .ta-files in all subfolders and classify them. If not, uncomment the standard path for .ta-files in one single directory

* args[2] = the classifier you want to use

* args[3] = N (unless you have a good reason to set this to other values)

* args[4] = 0 (for audio) or args[4] = 8 (for ultrasound), this applies a highpass filter at 8kHz or no highpass filter

* args[6] = F (set to TRUE, if you would like one .tc-output file per WAV file). Note that the total output of all ID scores for all WAV files and detected species will be written to a file called "IdTotalTotal.csv" anyway

* args[7] = 200 (200 files are processed at one time, used to reduce memory use)

* args[10] = path of the "SpeciesList.csv"-file --> SpeciesList.csv has to be the same as in the building process for the Classifier

* run the script (it can take a long time)

* you will find the ID results in IdTotalTotal.csv: Group.1 is the name of the WAV-file, then follow the columns with the ID scores for individual species, some aggregate parametres for sound features, Ind is the max ID score in the WAV file and SpMAXF2 is the species/class with that maximum score.