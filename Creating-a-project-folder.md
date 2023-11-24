This Wiki page describes how project folders should be created in the Glascher Lab to insure efficient usage by all people people involved.

## Creating a project folder

You should create a folder on the dendrite with your user name (in small caps) under `/projects/crunchie` (e.g. /projects/crunchie/glaescher). This folder will hold all the project folder for each of your experiments/studies.

### Project-specific groups

The project folder should have a project specific group with you, me, and everyone else involved in the data analysis as members. You can find out to which groups you belong by typing `groups` in the Linux terminal.

### Project names

If you have scheduled a project presentation and have filled out the respective from (can be found on the ISN wiki) you need to specify a project name (or project folder). The name should be brief, so that the paths don't get too long (e.g. "sft" is better than "social_foraging_task"). Sometimes your project involves several planned experiments (e.g. a behavioral pilot, an online study, and EEG/fMRI study). Several experiments should be only included in the same project folder if (a) the task used in different studies is identical, or (b) the data for different studies were collected with identical participants. Otherwise, it is better to keep the data from different experiments/studies separate in different project folder (e.g. "sft_online" an "sft_eeg"). **Note:** While the data from different studies should be kept separate, they can (and should!) still belong to the same file group (e.g. "sft_online" and sft_eeg" should belong to the same "sft" file group.

Once you decided on your project name and have given your project presentation, IT will check the project name for duplicates and (among other things) create a file group for the project with you and the PI as members (and other reserachers that you specified in the form).

If you do not have a file group for your project yet and have already worked on the data, please send the project name to Peter (p.kammer@uke.de) and ask him to create a file group for your project.

### Setting the setgid-bit

The primary advantage of having project specific groups, that each group member can add/modify files in the folder (but not anyone else). This insures, that I will be able to continue working with the project after the primary person for the project has left the institute. This can be easily accomplished during the creation of the project folder by setting the setgid-bit. This is a special file permission (under Linux and Mac) that causes each new file added to the project will have the project-specific group. Thus, it is beneficial to set this file permission at the very beginning of the project and then you can just forget about it. This file permission is set using the following command on the Linux terminal:
```
chmod g+ws /path/to/your/top-level/project/folder
```
This will give the group member write permissions in the project folder and any folders and files created in it.

**Important**: the gid bit should only be set for directories, not files.

### "I already have a project folder, but without the setgid bit."

It is possible to do the above mentioned step posthoc, when you already have the project folder with substantial work / analyses / results in it. You still use the `chmod` command from above *for the top-level project folder* (as above). In addition, you will ahve to change the group of each file and folder in the project folder with the following commands:
```
find /path/to/your/top-level/project/folder -type d -exec chgrp <group name> {} \;
find /path/to/your/top-level/project/folder -type f -exec chgrp <group name> {} \;
find /path/to/your/top-level/project/folder -type d -exec chmod g+ws {} \;
find /path/to/your/top-level/project/folder -type d -exec chmod g+x {} \;
find /path/to/your/top-level/project/folder -type f -exec chmod g+w {} \;
```
where `<group name>` is the file group of your project. (`-type d` and `-type f` will selection directories and files respectively; `g+wx` will give write and execute permission, `g+w` will give only write permissions to the group. You need to "execute" a directory to enter it).

Now you should be all set. More information on file permission under Linux can be found [here](https://www.liquidweb.com/kb/how-do-i-set-up-setuid-setgid-and-sticky-bits-on-linux/)

In the next step, you can make you project folder a DataLad dataset to enable Git-style logging of your projects and other features (like branching etc.).
