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
├── <sub-02 until sub-43> omitted
└── task                               all files for running the experiental task
```
The subject-specific folders (e.g. `sub-01`) has a subfolder for each data modality:
```
sub-01
├── anat                               anatomical image (structural T1)
├── beh                                behavioral data
├── eeg                                EEG data
├── et                                 eye-tracking data (non-standard name)
├── fmap                               field map (phase/magn images)
└── func                               functional MRI data (EPI)
``` 
If there are multiple data collection sessions (e.g. on separate days), then you can insert a `ses-01` etc. level under the subject-level.

The `derivatives` contains all derived data and analyses (e.g. behavioral modeling, image preprocessing, statistical analyses etc.)
```
derivatives/
├── analysis                           statistical analyses
│   ├── first_level                    subject-specific analyses
│   │   ├── sub-01
│   │   │   └── model_onset            name of analysis
│   │   ├── sub-02 (omitted)
│   └── second_level                   group-wise analyses
│       └── model_onset                same name as in first_level
├── modeling                           computational modeling
│   ├── ActiveInference                modeling approach 1
│   ├── kToM                           modeling approach 2
│   └── stan
└── preprocessed                       preprocessed neuroimaging data (parallel pipelines at this level)
    ├── sub-01                         for each subject (this are the input to the statistical analyses
    │   ├── anat                       preprocessed T1
    │   ├── fmap                       preprocessed Fiedmap data (and derived images (e.g. VDM)
    │   └── func                       preprocessed EPI
    ├── sub-02 (omitted)
```
