Your project folder should adhere to the [Brain Imaging Data Structure (BIDS)](https://bids.neuroimaging.io/) format. This is a standardized way to organize files and folder names and create specific metadata in a machine readable format (mostly JSON files). You can familiarize yourself with the BID format using [this link](https://bids-standard.github.io/bids-starter-kit/).

## The BIDS folder tree

The BIDS folder tree specifies certain folders and their contents. Here is one example for the top-level folders (and the description of their contents) from an fMRI study (matchpennies)

```
.
├── code                               project-specific script/programs etc.
├── containers                         docker/singularity container files (e.g. fmriprep)
├── derivatives                        preprocessed data, modeling results, statistical analysis
├── doc                                general documentation for the project
├── plots                              data plots and results figures
├── sourcedata                         the original datafiles (e.g. DICOM, BDF etc.)
├── sub-01                             raw (unprocessed) data files for each subject
├── <sub-02 until sub-42> omitted
├── sub-43
└── task                               all files for running the experiental task
```
