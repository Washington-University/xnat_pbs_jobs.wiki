# Setting up to run CCF Pipeline Processing on the WUSTL CHPC Cluster

## Get a CHPC account

The [Connectome Coordination Facility (CCF)](https://www.humanconnectome.org/ccf) Pipeline Processing is currently run on the [Washington University in St. Louis (WUSTL)](https://www.wustl.edu) [Center for High Performance Computing (CHPC)](http://chpc2.wustl.edu) cluster.

You will need to get an account on the CCF cluster in order to perform CCF Pipeline Processing using the [Human Connectome Project (HCP)](https://www.humanconnectome.org) [Pipeline Scripts](https://github.com/Washington-University/Pipelines).

You can start the process of getting an account by emailing the CHPC cluster administrator (Malcolm Tobias) at 
<mtobias@wustl.edu>.

In order to run the pipelines and have appropriate access to the data stored in the XNAT archive and the scratch directories, your CHPC account will need to be in the following groups: `1033(connectome)` and `60022(hcpx)`.

For other related activities, your account should also be in the groups: `60023(hcpi)` and 60026(hcp_open)`.

Be sure to request that your account be in these groups when asking for the account to be created. You will probably have to get approval from Dan Marcus <dmarcus@wustl.edu> to be included in those groups.

## Login to your CHPC account to verify access

If your desktop system is Linux system or a Mac OSX system, you should be able to start up a terminal window and issue the following commands to login to the CHPC. If your desktop system is a Windows system, you will need to use a terminal emulator/SSH client program like [MobaXterm](https://mobaxterm.mobatek.net), [PuTTY](http://www.putty.org), or [Xshell](https://www.netsarang.com/products/xsh_overview.html0. (If you already have an SSH client program you're happy using, feel free to keep using it.)

Once you are running your Terminal/SSH Client and your CHPC account has been created, you should be able to access your account using the following commands. For these examples, we'll assume that your CHPC account is named `<youraccount>`. You will need to substitute your actual account name (e.g. `tbbrown`) for `<youraccount>` in the examples below.

    $ ssh -Y <youraccount>@login.chpc.wustl.edu

## Install this repository in your CHPC account

The tools in this [repository](https://github.com/Washington-University/xnat_pbs_jobs) are intended to submit the necessary jobs to the cluster job scheduler to run the HCP Pipelines. You will want to install the tools from this repository into your CHPC account. 

The intent is for you *not* to be doing code development (e.g. editing) these tools from your CHPC account. So you won't want to clone this repository into your CHPC account. Instead 