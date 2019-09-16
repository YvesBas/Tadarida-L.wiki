Interpreting the result of a classification can be a complex task. Here we give some examples of analysis steps you can perform on your ID results.

### Checking ID performance

For checking ID performance you need manually identified WAV files. In order to cut down the amount of ID work involved, we did the following: 

In our example of _Crex crex_ ID, we applied the Classifier to many thousands of recordings. In order to get a nice representative picture, we wished to manually check the ID result for a representative sample of the automatic IDs. So we wanted to stratify the ID scores (which had a range from 0.0 to 0.81) into 9 classes and then randomly sample 10 WAV files from each class. This results in 90 WAV files which had to be manually checked.

This script was used to perform this:
`#####################################################################################
#
#   TADARIDA -  a toolbox for Animal Detection on Acoustic Recordings
#
#   Bas, Y, D Bas & J-F Julien (2017): Journal of Open Research Software 5: 6. 
#                                      DOI: https://doi.org/10.5334/jors.154  
#
#   StratifiedSamplingRecordingsCrex.R
#
#   sample a number of WAV files stratified on the basis of their ID scores
#   and copy those files to a specific directory for manual checking of the Crex ID
#   and thus checking the performance of the Classifier
#
#   Input:    IdTotalTotal.csv  [ouput file of a classification]
#             .ta-files of the classification process
#
#   Output:   a stratified sampled list of WAV-files evenly sampled from the ID score classes
#             these WAV files are copied into a selectable folder for easy manual ID
#
#   Yves Bas 13-09-2019
#
#####################################################################################

library(data.table)
setwd("e:/Montpellier/Crex/R_scripts/2019_09_14_Build_Crex_Classifier_2")
write_directory = getwd()
# this is the output file of the Classifying process with all the species ID scores
IdTotTot=fread(paste0(write_directory,"/IdTotalTotal.csv"))
str(IdTotTot)
# how many files per ID score class ?
NSamplePerClass=10
# where are the WAV files?
FolderW="n:/00_Audio/Wachtelkoenig_Projekt/2019/subset with ta files"
# where should the sampled WAV files be copied?
NewDir=paste0(getwd(),"/FileSelected")

# aggregate ID scores of the species of interest (Crecre = Crex crex in this case)
# to the max ID score per WAV file
ScoreCrecreMax=aggregate(IdTotTot$Crecre,by=list(IdTotTot$Group.1),FUN=max)
# Create score classes by rounding to one decimal digit, so classes are 0.1 wide
ScoreCrecreMax$ScoreClass=round(ScoreCrecreMax$x,1)
# show distribution of ID scores among the score classes
table(ScoreCrecreMax$ScoreClass)

FileSelected=ScoreCrecreMax[0,]
# loop that is repeated for every score class (0.1 wide)
for (i in 1:nlevels(as.factor(ScoreCrecreMax$ScoreClass)))
{
  # 
  ScoreSub=subset(ScoreCrecreMax,ScoreCrecreMax$ScoreClass==levels(as.factor(ScoreCrecreMax$ScoreClass))[i])
  # randomly sample NSamplePerClass files for each score class
  ScoreSel=ScoreSub[sample.int(nrow(ScoreSub),NSamplePerClass),]
  # append the selected files to the total file list in FileSelected
  FileSelected=rbind(FileSelected,ScoreSel)
}

# make a list of all WAV files in the WAV folder
ListW=list.files(FolderW,pattern=".wav$",full.names=T,recursive=T)
# make a list of all files that were sampled 
PathSel=subset(ListW,basename(ListW) %in% FileSelected$Group.1)
# a list of all the subdirectories
SubDirs=basename(dirname(PathSel))
# account for equal file names 
# (which can occur if your field recorder does not use a unique site ID in the WAV file name)
# for example AudioMoth produces this problem
SubDirsU=unique(SubDirs)
# create the directory where the sampled WAV files will be copied to
dir.create(NewDir)
# create subdirectories
NewSubDir=paste0(NewDir,"/",SubDirsU)
for (i in 1:length(NewSubDir))
{
dir.create(NewSubDir[i])
}

NewNames=paste0(NewDir,"/",SubDirs,"/",basename(PathSel))

file.copy(from=PathSel,to=NewNames)

# names of the WAV files for the manual ID checking table
# I open this in Excel and then create a column with my manual IDs
fwrite(FileSelected,paste0(NewDir,"/manualIDcheck.csv"))

############### end of script ##################`











