[DataLad](www.datalad.org) is a software tool that is built on Git and git-annex and enables the journaling of entire data set (including large files which usually canno be save to GitHub). This is a very useful tool to keep a record of different stages of a project, try out different analyses in different branches, which can be later merged or discarded, Derived sub-datasets for specific preprocessing pipelines and analyses that can be published independently later on, and to [mirror a data set onto and online repo]().

All projects in the Glascher Lab should be managed using DataLad and [BIDS](https://github.com/GlascherLab/LabWiki/wiki/Organizing-a-project-folder-with-BIDS), even if they are "only" behavioral studies.

A brief conceptual overview of the features of DataLad can be found an [introductory chapter](https://handbook.datalad.org/en/latest/intro/executive_summary.html) in the [DataLad Handbook](https://handbook.datalad.org/en/latest/). The handbook provides a comprehensive tutorial, which covers all the features of DataLad by creating and exemplary dataset. Working through the tutorial will likely take 2-3 days, but it's time that is well invested.

Adina Wagner, one of the developers of DataLad, gave a workshop in our institute a few years ago. You can find her online course [here](https://psychoinformatics-de.github.io/rdm-course/). The nice thing about this course is the focus on research data and it covers additional topics (e.g. what is a good file name?), but it not as comprehensive as the handbook.

# Getting Started

It is probably best practice to make a project folder a DataLad dataset even before you populated the folder with data files. This can be done using the following DataLad command:
```
cd /path/to/your/project/folder
datalad create -c text2git --description="Description and location of the project" .
```
The dot (`.`) refers to the current directory (to which you just cd'd and for which oyu have prepared the setgid-bit). Therefore, DataLad will create its files in the this folder. If you replace `.`with a name, then DataLad will create a folder by this name in the current directory and create its files there. 

Please check out [Chapter 1](https://handbook.datalad.org/en/latest/basics/basics-datasets.html) of the DataLad handbook for more details.

# Basic commands

Now you can populate your project folder with data files, code, documentation etc. You can check the status of your dataset with
```
datalad status
´´´

This will give a git-like status report and list unlogged files and folders.

You can log all new edits to a dataset (e.g. new files, but also chagnes to existing ones) with

```
datalad save -m "commit message"
```

The Handbook has [some recommendation|(https://handbook.datalad.org/en/latest/basics/101-102-populate.html) on how to write good commit messages and what do to, if you forget to include the commit message in your `datalad save` command.

## How often should I save changes to my dataset?

You should use `datalad save` *frequently*, whenever you have accomplished a small task. This will create a detailed record of all the things you have done with your data set.

## Use a CHANGELOG file for documenting implmentation of analyses etc.

Even through the BIDS format does not explicitly call for a CHANGELOG file, I highly recommend starting one. This can be used keep a log of larger tasks that are implemented in the data set (e.g. a particular preprocessing pipeline, an specific analysis, a certain computational model etc.). The CHANGELOG files should be a plain text files, with entries that are dated and an unformatted text of the changes that have been implemented. Ideally, you would also list DataLad identifiers (to be retrieved with `datalad status`) that are associated with the changes implemented in a particular entry.