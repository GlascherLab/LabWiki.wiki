Your project folder should adhere to the [Brain Imaging Data Structure (BIDS)](https://bids.neuroimaging.io/) format. This is a standardized way to organize files and folder names and create specific metadata in a machine readable format (mostly JSON files). You can familiarize yourself with the BID format using [this link](https://bids-standard.github.io/bids-starter-kit/).

## The BIDS folder tree

The BIDS folder tree specifies certain folders and their contents. Here is one example from and fMRI study (matchpennies)

```
.
├── code
├── containers
├── derivatives
├── doc
├── plots
├── sourcedata
├── sub-01
├── <sub-02 until sub-42> omitted
├── sub-43
└── task
```
