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

### 2.) & 3.) detecting sound events (DSEs) and extracting features and storage in .ta-files


