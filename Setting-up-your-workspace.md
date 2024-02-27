# Useful software package to install

* MATLAB: information on how to run MATLAB on ISN server can be found [here](https://www.nin.uke.uni-hamburg.de/foswiki/bin/view/IT/MatLab) including instruction on how to install MATLAB on a laptop with a university network licence.
* R / RStudio
* Python (e.g. through Anaconda)
* Coding editor of your choice (e.g. PyCharms, Visual Studio Code, Atom)
* Git / [Datalad](https://www.datalad.org/#install)
* Reference Manager (e.g. [Mendeley](https://www.mendeley.com), [Zotero](https://www.zotero.org/)). I prefer [Paperpile](https://paperpile.com/) because it integrates well with Google Docs
* MS Office: ISN will supply you with a license. Please ask Peter Kammer.
* VNC Client: VNC (Virtual Network Client) is used to work on ISN servers from within the institute and also remotely. A good client for Macs is [RealVNC](https://www.realvnc.com/de/connect/download/viewer/). Setting up a connection to the ISN servers is described below
* SFTP client for connection to the special "neuronas" server (gateway to the behavioral labs) (see below). A good client for Macs is [Forklift](https://binarynights.com/), which is actually a full-fledged, two-pane file browser



# Working on an ISN server

To connect to a server from within the institute using VNC, you need to configure a new connection using the format "server name:display port", where the displayport is your user id on the ISN server plus 5900. To calculate the individual displayport, please "ssh" to our server "dendrite" (`ssh dendrite`) on a terminal, and the type `echo $(($UID + 5900))` on the prompt. In your VNC client configuration, configure the connection as "dendrite:displayport". where displayport is the result of the terminal command above.

# Working on an ISN server remotely

The institute does not provide a real VPN connection (due to restriction from UKE IT Dept). Rather, you can connect with a VNC client remotely and you only get the same window on the server as if you were working from within the institute. Connections involve a special USB key and authenticating twice to get access. Instructions on how to setup a remote connection to ISN servers can be found [here](https://www.nin.uke.uni-hamburg.de/foswiki/bin/view/IT/HowToUseVPN).

# Using the behavioral labs

The computer in the behavioral labs are all kept identical in terms of hardware and settings (and also mostly in terms of software). To achieve this, they are isolated in a special subnet that is only accessible via the gateways server "neuronas". In order to copy experimental files (e.g. PTB) onto the computers in the behavioral labs for running experiments. You first have to copy them onto the "neuronas" server. On Mac/Linux you can either use the command `sftp` or open a connection to neuronas in your sftp client (e.g. ForkLift). Then, in the behavioral labs, you can use the SFTP client (usually located on the Windows Desktop) to copy your files from neuronas to the local computer for running the experiment.


