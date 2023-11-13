Each project in the Glascher Lab should be organized according to the following principles (details explained below=:
1. Management of the project using DataLad
2. Folder and file organization according to BIDS
3. Mirroring of project to GIN
4. Sufficient backups of all files (see below)

# Original data location

The original data are the most valuable and should be stored in location, in which they are automatically backup, so that they can be retrieved again, if the working directory of a project is compromised (for whatever reason).

## MRI data

The DICOM images obtained in the scanner are transferred into the DICOM database by the MR technicians after the session is completed. The data based is backuped multiple times. DICOM images can be retrieved by using the `dicq` command line tool on a computer connected to the ISN LAN network.

### Retrieving and converting DICOM data

## EEG data

EEG data are not automatically transferred to ISN network. It is the responsibility of the project leader to copy the original data files (*.bdf/xdf/edf) to a safe location. To do so, please create a folder in `/common/raw/eeg/<your project name>` and copy all the raw data files there. There is no specific folder structure, but it may make sense to create subfolder for each subject (or group of subjects). Please make sure that the folder is readable by other users as well (e.g. check the read permissions for others or change the user group of the project folder to your project group and set the gid bit (see [here](https://github.com/GlascherLab/LabWiki/wiki/Creating-a-project-folder) for details)

## Behavioral and physiological data

Behavioral (e.g. log files, also from the scanner) and physiological data (eye-tracking, skin conductance, heart rate) should be copied to a folder names `/common/raw/behave/<your project name>` and `/common/raw/phys/<your project name>`respectively.

If all your neural and physiological data are in the same data file (edf/xdf) because you have used [Lab Streaming Layer](https://github.com/GlascherLab/LabWiki/wiki/Lab-Streaming-Layer) you should write a small README file (stored in the eeg folder) explaining what data sources are collected in the edf/xdf file.

# Project location

The project folder is the main working folder, where data processing, computational modeling, and statistical analyses are run.
