## Using Tadarida-L to extract specific features in order to allow classification without subsequent Random Forest

This example describes a workflow for the example of [corncrake](https://en.wikipedia.org/wiki/Corn_crake) calls (_Crex crex_):

![Corncrake (Crex crex) spectrogram](https://user-images.githubusercontent.com/14326464/64537795-cbe6f780-d31b-11e9-93a7-826ec613afad.png) 

[Corncrake call example](https://github.com/YvesBas/Tadarida-L/files/3590915/Zinnwald_Saxony_WK12_2019_06_21_23_34_24.zip)

### AIMS
* to extract DSEs (detected sound events) and their features from WAV-file training set of _Crex crex_ files
* Identify those helpful features to automatically detect _Crex crex_ in WAV files

### DATABASIS FOR THIS EXAMPLE
* Field audio recordings made with [microSoundRecorder hardware and software](https://forum.pjrc.com/threads/52175-Audio-Recording-Logging-to-SD-card-gt-microSoundRecorder?p=208945&viewfull=1#post208945)
* WAV-format, 48ksps sample rate, 10 - 22kHz unfiltered audio
* 20 sites in Eastern Germany, Osterzgebirge
* each site has been surveyed for at least 5 nights [19:00 to 08:00]
* recordings were made like this: 1 min recording, 1 min recording, 2 min pause 
* in total, about 400Gbytes of WAV file data were produced

### ANALYSIS STEPS
Because of the large amount of WAV files and hence the resulting analysis time, we first used a subsample of the WAV files for feature extraction. We chose only files from those sites where _Crex crex_ was known to occur:

1.) SUBSAMPLES for FEATURE EXTRACTION
* 10 sites [12, 14, 03, 11, 15, 16, AM01, 02, 09, 17]
* only 21st June, 23:00 to 22nd June, 04:00h 2019
* split one-minute-WAV-files into 5-sec files for better and faster treatment with TADARIDA-L
--> [Kaleidoscope Viewer](https://www.wildlifeacoustics.com/products/kaleidoscope-pro) (free version) can be used for fast splitting of the files

_**Settings for Kaleidoscope:**_

INPUTS:
* choose input directory
* WAV files, 1x time expansion factor
OUTPUTS:
* choose output directory 
* split to max duration, seconds: set this to 5 seconds
* WAV files, split channels
* None compression
* do not tick ZC files
* disable noise filtering
* Extract GPS disabled
--> After that you should have successfully splitted your WAV files into 5 second chunks

2.) FEATURE EXTRACTION USING TADARIDA-L

* 18160 files (8.5Gybtes) with 5 seconds length each were treated with TADARIDA-L version 2.1
* Settings: 1x time expansion, 1x time expansion, low frequency mode
* Set "Parallelism" according to the processor power of your computer, default is 4
* Processing this subset of files took about 100 minutes on an i5 6200-U 2.4GHz laptop with 2 kernels and 8GB RAM
*  