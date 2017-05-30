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
`login.chpc.wustl.edu`.*

You may be told that the `The authenticity of host 'login.chpc.wustl.edu'
can't be established.` You can enter `yes` to confirm that you want to
continue connecting.

You should then be prompted for your password. Enter the password that was
supplied to you when you were provided the information for your new account. 

Next, follow the instructions provided at [How do I change my password?](http://mgt2.chpc.wustl.edu/wiki119/index.php/How_do_I_change_my_password%3F)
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
following command.

    $ wget https://github.com/Washington-University/xnat_pbs_jobs/archive/v1.5.0.tar.gz

Don't forget to substitute the actual version number for `v1.5.0` in the above
command.
