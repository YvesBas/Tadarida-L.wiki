We trained Tadarida with sound files of corncrake (_Crex crex_), noise files and other labelled bird call sound files. So we now have a working Classifier. How to do the training, has been explained [HERE](https://github.com/YvesBas/Tadarida-L/wiki/Training-Tadarida-for-classification-of-a-nocturnal-bird). 

This WIKI page explains how to apply this Classifier to sound files with unknown content.

The classification process (also called automatic identification) requires four steps: 1.) preparing the WAV files, which should be in Mono format and no longer than 5 seconds (larger files can be easily split); 2.) detecting sound events (DSEs) in the unknown WAV files; 3.) extracting features from the detected sound events (stored in .ta-files), 4.) applying the Classifier to the .ta-files. 

For steps 1.), the program Kaleidoscope was used. Steps 2.) and 3.) are performed with the GUI-based program Tadarida-L. Step 4.) was performed with the R-script Ta_Tc.R 

### 1.) preparing the WAV files



