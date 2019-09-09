## Using Tadarida-L to extract specific features in order to allow classification without subsequent Random Forest

This example describes a workflow for the example of corncrake calls (_Crex crex_)

### AIMS:
* to extract DSEs (detected sound events) and their features from WAV-files of _Crex crex_
* to use the helpful features to automatically classify WAV files with detected _Crex crex_

### DATABASIS
* Field audio recordings made with microSoundRecorder [HERE](https://github.com/WMXZ-EU/microSoundRecorder/wiki)
* WAV-format, 48ksps sample rate, 10 - 22kHz unfiltered audio
* 20 sites in Eastern Germany, Osterzgebirge
* each site has been surveyed for at least 5 nights [19:00 to 08:00]
* recordings were made like this: 1 min recording, 1 min recording, 2 min pause 
* in total, about 400Gbytes of WAV file data were produced

### ANALYSIS STEPS
Because of the large amount of WAV files and hence the resulting analysis time, we first used a subsample of the WAV files for feature extraction. We chose only files from those sites where _Crex crex_ was known to occur:

SUBSAMPLE for FEATURE EXTRACTION
* 10 sites [12, 14, 03, 11, 15, 16, AM01, 02, 09, 17]
* only 21st June, 23:00 to 22nd June, 04:00h 2019
* 