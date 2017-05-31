# Setting up to run CCF Pipeline Processing on the WUSTL CHPC Cluster

## 1. Get a CHPC account

The [Connectome Coordination Facility (CCF)](https://www.humanconnectome.org/ccf)
Pipeline Processing is currently run on the [Washington University in St. Louis (WUSTL)](https://www.wustl.edu)
[Center for High Performance Computing (CHPC)](http://chpc2.wustl.edu) cluster.

You will need to get an account on the CCF cluster in order to perform CCF
Pipeline Processing using the [Human Connectome Project (HCP)](https://www.humanconnectome.org)
[Pipeline Scripts](https://github.com/Washington-University/Pipelines).

You can start the process of getting an account by emailing the CHPC cluster
administrator (Malcolm Tobias) at <mtobias@wustl.edu>.

In order to run the pipelines and have appropriate access to the data stored in
the XNAT archive and the scratch directories, your CHPC account will need to be
in the following groups: `1033(connectome)` and `60022(hcpx)`.

For other related activities, your account should also be in the groups:
`60023(hcpi)` and 60026(hcp_open)`.

Be sure to request that your account be in these groups when asking for the
account to be created. You will probably have to get approval from Dan Marcus
<dmarcus@wustl.edu> to be included in those groups.

## 2. Login to your CHPC account to verify access and change your password

If your desktop system is Linux system or a Mac OSX system, you should be able
to start up a terminal window and issue the following commands to login to the
CHPC. If your desktop system is a Windows system, you will need to use a
terminal emulator/SSH client program like [MobaXterm](https://mobaxterm.mobatek.net),
[PuTTY](http://www.putty.org), or [Xshell](https://www.netsarang.com/products/xsh_overview.html).
(There's nothing "endorsed" about the listed terminal emulator/SSH client programs.
If you already have an SSH client program you're happy using, feel free to keep
using it.)

Once you are running your Terminal/SSH Client and your CHPC account has been
created, you should be able to access your account using command similar to the
following commands.

For the examples in this documentation, we'll assume that your CHPC account is
named `<youraccount>`. You will need to substitute your actual account name
(e.g. `tbbrown`) for `<youraccount>` in the examples.

    $ ssh -Y <youraccount>@login.chpc.wustl.edu

*Note: Your SSH client may have some other mechanism for using SSH to connect
to your account on the CHPC. But the "machine" you should connect to is
`login.chpc.wustl.edu`. The `-Y` in the above command enables X11 forwarding.
That is, it sets things up so that GUI-based programs that you run while logged
in to your CHPC account show there interface on your local system. You will need
to enable X11 forwarding using whatever mechanism your SSH client uses
in order to use GUI-based programs (like emacs or gedit mentioned below) while
logged in to your CHPC account.*

You may be told that the `The authenticity of host 'login.chpc.wustl.edu'
can't be established.` You can enter `yes` to confirm that you want to
continue connecting.

You should then be prompted for your password. Enter the password that was
supplied to you when you were provided the information for your new account. 

Next, follow the instructions provided at
[How do I change my password?](http://mgt2.chpc.wustl.edu/wiki119/index.php/How_do_I_change_my_password%3F)
to change your CHPC account password.

You may want to create SSH keys for accessing the CHPC cluster so that you
do not have to enter your password every time you open up a terminal/SSH
connection to your account on the CHPC cluster. Doing so is not (yet) covered
in this documentation.

## 3. Install this repository in your CHPC account

The tools in this [repository](https://github.com/Washington-University/xnat_pbs_jobs)
are intended to submit the necessary jobs to the cluster job scheduler to run
the HCP Pipelines. You will want to install the tools from this repository into
your CHPC account. 

The intent is for you *not* to be doing code development (e.g. editing these tools
from your CHPC account). So you won't want to clone this repository into your CHPC
account. Instead, you should visit the [release page](https://github.com/Washington-University/xnat_pbs_jobs/releases)
for this repository and find out what the latest release is. In these instructions,
we'll assume that the latest release is `v1.5.0`. You'll need to substitute the
actual latest release for `v1.5.0` in the example commands below.

There are a number of different ways you can download the code from this repository
into your CHPC account (e.g. using a browser on your desktop system, downloading
the `.zip` or `.tar.gz` file to your desktop system, and then transferring the
file over to your CHPC account). But the most straightforward way to get the code
is to use the `wget` utility that is available on the CHPC. To do so, issue the
following commands:

    $ cd ${HOME}
    $ mkdir pipeline_tools
    $ cd pipeline_tools
    $ wget https://github.com/Washington-University/xnat_pbs_jobs/archive/v1.5.0.tar.gz
    $ tar xvf v1.5.0.tar.gz
    $ ln -s xnat_pbs_jobs-1.5.0 xnat_pbs_jobs
    $ rm v1.5.0.tar.gz

Next, you need to set the environment variables that are used by these tools.

There are a number of text editors installed on the CHPC systems for you to use:
emacs, nano, vi/vim, and gedit. If you are not familiar with any of these and
don't know which one to use, just use gedit for now. It has a fairly standard,
menu-based GUI interface.

Open gedit with the following commands:

    $ cd ${HOME}
    $ gedit .bash_profile

Add the following environment variable setting lines to the end of the
`.bash_profile` file.

    # Indicate that our compute cluster is the CHPC cluster
    export COMPUTE=CHPC
    
    # Indicate that we are using CHPC clster version "2.0"
    export CLUSTER="2.0"

    # Code and scripts for submitting XNAT-aware PBS jobs to run HCP pipelines
    export XNAT_PBS_JOBS=${HOME}/pipeline_tools/xnat_pbs_jobs

Be sure to save your changes to the `.bash_profile` file. After you've saved your
changes, you will need to log out and log back in to your CHPC account for these 
environment variable settings to take effect.

## 4. Install a repository of example control files for job submitting

The tools in this repository make use of control files. You will be editing these
control files to determine some aspects of how jobs are submitted.

For example,
* The resource limits for certain jobs are specified in *initialization* files. 
* The amount and kind of output produced on screen as jobs are submitted is
  controled by settings in *configuration* files.
* The sessions and subjects processed are specified in *input data* files

Examples of these control files are in a separate repository.

It will be common for you to edit these files to control the jobs you submit.
Even though you may seldom make changes that should alter the contents of the
actual control repository, we'll get the control file examples as a clone of
the resository instead of as an installation of a release.

Get the control files repository using the following commands:

    $ cd ${HOME}
	$ cd pipeline_tools
	$ git clone https://github.com/Washington-University/xnat_pbs_jobs_control.git









## x. Set up environment

Before trying to submit any jobs, you will need to set up some environment variables.

A number of text editors are installed on the CHPC systems and available for you to
use: emacs, nano, vi/vim, and gedit. If you don't know which one to use, just
use gedit for now. You can start gedit by simply typing `gedit` at the command
line.

In your text editor, open the file `~/.bash_profile` and add the following
environment variable setting lines at the end of the file.

    # Indicate that our compute cluster is the CHPC cluster
	export COMPUTE=CHPC
    
    # Indicate that we are using CHPC cluster version "2.0"
	export CLUSTER="2.0"
	
    # Code and scripts for submitting XNAT aware PBS jobs to run pipelines
	export XNAT_PBS_JOBS=${HOME}/pipeline_tools/xnat_pbs_jobs

	# Control files for XNAT PBS JOBS
	export XNAT_PBS_JOBS_CONTROL=${HOME}/pipeline_tools/xnat_pbs_jobs_control
	






