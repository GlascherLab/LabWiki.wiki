The **G**erman **I**nfrastructure for **N**euroscience (GIN) is a dedicated Europe-based cloud server for hosting neuroscience project. Currently there are no size limits on the projects and GIN repos can be created privately, so that only project members and collaborator can view, retrieve edit the files. If later on the decision make the dataset (or parts of it) public, this can be done easily and an official DOI can be also obtained through GIN. 

Each project in the lab that we decide should be hosted on GIN will get a repo using my account (glaescher) and upon creation you will get an invite to the repo.

DataLad can be configure to work with GIN and push changes in the dataset to the GIN server. Details can be found in the online course [(episode on remote collaboration)](https://psychoinformatics-de.github.io/rdm-course/03-remote-collaboration/index.html) and in [Chapter 8](https://handbook.datalad.org/en/latest/basics/101-139-gin.html) of the DataLad handbook.

Here is a visual overview outline of the necessary steps to to host a project on GIN and collaborate with other researchers remotely. More detailed explanations below.

![Overview of emote collaborations using GIN repo](https://github.com/GlascherLab/LabWiki/blob/main/supporting_material/images/datalad_gin_collab.png)

# Prerequisites
By default GIN repos are private and only the owner and invited collaborators can view the files. If a collaborator needs to download the dataset, s/he will have to register an account on GIN and upload his/her SSH keys (as explained [here](https://handbook.datalad.org/en/latest/basics/101-139-gin.html#prerequisites)).

# Creating a repo on GIN
There are several ways to create a repo for hosting a project (dataset) either through the web interface or with a dedicated Datalad command (`datalad create-sibling-gin`). Both methods are explained [her](https://handbook.datalad.org/en/latest/basics/101-139-gin.html#publishing-your-dataset-to-gin). 

**IMPORTANT:** A GIN repo has a default branch called `master`. This used to be the same on GitHub, but recently GitHub changed its default branch to `main`. Thus, if you `push` your dataset to GIN (as explained below) it will reside on the `main` branch, while GIN still keeps the the `master` branch as a default. It is recommended to change the default branch in GIN to `main` immediately after the first `push` to GIN. This can be done in the web interface of the GIN repo, by clicking Settings/Branches/Default Branch.

# Hosting and sharing a project on GIN
Once you (as the owner of the project) have created a Datalad dataset of your project on your local computer (`datalad create ...`), you can set up a mirror on the GIN repo that you have just created. Ideally, the names of the projects are identical (but they don't have to be). To register the GIN mirror, you create a "sibling" in datalad, using the following command (if hte GIN repo already exists):
```
cd /path/to/the/project
datalad sibling add -d . --name gin --url git@gin.g-node.org:/<user>/<repo>.git
```

You can obtain a list of all the siblings of a dataset with
```
datalad siblings
```

Then you can copy (mirror) you project to the GIN repo with
```
datalad push --to gin
```
You can continue working with the master version of the project on your local computer, logging all changes with `datalad save ...` and using the same `push` command to update the GIN repo.

Note that when a collaborator makes some changes to his local copy and pushes them to origin (the gin server) (see below), then you (as the dataset owner) first need to merge his changes into your local dataset with `datalad update -s gin --how merge`(see also below), before you can push you new changes to GIN with the command above.

# Downloading a project from GIN (as a collaborator)
As collaborator you have to first install Datalad (e.g. using [Homebrew](https://docs.brew.sh/Installation) on a Mac with the command `brew install datalad`). This will install Datalad and several dependent packages. Then, you need to register an account with GIN and upload your SSH Keys (see [here](https://handbook.datalad.org/en/latest/basics/101-139-gin.html#prerequisites).

You can then download the dataset by cloning a local copy of the private repository:
```
datalad clone git@gin.g-node.org:/<user>/<repo>.git
```
At this stage, you dataset will only contain the metadata. You can then retrieve the actual files with
```
cd /path/to/local/copy/of/GIN/repo
datalad get .
```
Again you can check the different version/copies of the dataset with
```
datalad siblings
```
If you have `clone`d a dataset from GIN, this GIN repo will be know to datalad by default as `origin`

## Changing the dataset and updating the GIN repo
You can then work with the dataset, adding additional data, running analyses etc. and saveing them locally using
```
datalad save -m "commit message"
```
At some point you want to push your changes back the GIN repo to make them available for the owner of the project. You can do this using
```
datalad push --to origin
```
If the owner in the mean time has worked on the dataset as well and has `push`ed his changes to the GIN repo, then you (the collaborator) can first check these changes by using
```
datalad update -s origin
```
THe `-s` option signifies the sibling. This is a shortcut to the command `datalad update -s origin --how fetch`).

To merge these change with your local copy of the GIN repo, please use
```
datalad update -s origin --how merge
```

# Obtaining the changes from GIN repo (as the owner)
If you know that your collaborator had modified the dataset and `push`ed his change to the GIN repo, you can first check these changes with
```
datalad update -s gin
```
and merge these changes with
```
datalad update -s gin --how merge
```
