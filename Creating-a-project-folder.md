This Wiki page describes how project folders should be created in the Glascher Lab to insure efficient usage by all people people involved.

## Creating a project folder

You should create a folder on the dendrite with your user name under `/projects/crunchie` (e.g. /projects/crunchie/glaescher). This folder will hold all the project folder for each of your experiments/studies.

### Project-specific groups

The project folder should have a project specific group with you, me, and everyone else involved in the data analysis as members. You can find out to which groups you belong by typing `groups` in the Linux terminal.

### Project names

If you have scheduled a project presentation and have filled out the respective from (can be found on the ISN wiki) you need to specify a project name (or project folder). The name should be brief, so that the paths don't get too long (e.g. "sft" is better than "social_foraging_task"). Sometimes your project involves several planned experiments (e.g. a behavioral pilot, an online study, and EEG/fMRI study). Several experiments should be only included in the same project folder if (a) the task used in different studies is identical, or (b) the data for different studies were collected with identical participants. Otherwise, it is better to keep the data from different experiments/studies separate in different project folder (e.g. "sft_online" an "sft_eeg").

### Setting the setgid-bit

The primary advantage of having project specific groups, that each group member can add/modify files in the folder (but not anyone else). This insures, that I will be able to continue working with the project after the primary person for the project has left the institute. This can be easily accomplished during the creation of the project folder by setting the setgid-bit. This is a special file permission (under Linux and Mac) that causes each new file added to the project will have the project-specific group. Thus, it is beneficial to set this file permission at the very beginning of the project and then you can just forget about it. This file permission is set using the following command on the Linux terminal:
```
chmod g+ws /path/to/your/top-level/project/folder
```
This will give the group member write permissions in the project folder and any folders and files created in it.

