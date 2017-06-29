In your `XNAT_PBS_JOB_CONTROL` directory (i.e. the path specified in the `XNAT_PBS_JOB_CONTROL` environment variable) there are several files that are used to control the submission process for the Structural Preprocessing pipeline. If you do not have the `XNAT_PBS_JOB_CONTROL` environment variable set and/or haven't installed the XNAT_PBS_JOBS tools or the XNAT_PBS_JOB_CONTROL files, please see [Setting up to run CCF Pipeline Processing on the WUSTL CHPC Cluster](https://github.com/Washington-University/xnat_pbs_jobs/wiki/Setting-up-to-run-CCF-Pipeline-Processing-on-the-WUSTL-CHPC-Cluster)

The control files used are:

* `SubmitStructuralPreprocessingBatch.ini` 
   - Used to specify job submission parameters such as:
     + the stage of processing to complete (e.g. `PREPARE_SCRIPTS`, `GET_DATA`, `PROCESS_DATA`, `CLEAN_DATA`, 
       or `PUT_DATA`)
     + the name of the output resource to create with the results (e.g. `Structural_preproc`)
     + the resource limits for the processing job (e.g. Walltime limit, Memory Limit)
* `SubmitStructuralPreprocessingBatch.logging.conf`
   - Used to configure how much logging or debugging information is presented to you during job submissions.
* `SubmitStructuralPreprocessingBatch.subjects`
   - Used to specify the subjects for which to submit pipeline processing jobs
* `StructuralPreprocessing.SetUp.sh`
   - Contains environment variable settings and any other set up tasks that must be done before each 
     submitted pipeline processing job can be run.

Of these files, the `.subjects` file is the one you'll be editing most often.

## `SubmitStructuralPreprocessingBatch.subjects` - Specifying subjects to process

The `SubmitStructuralPreprocessingBatch.subjects` file contains a list of subjects for which to submit Structural Preprocessing pipeline jobs. The subjects are listed, one per line, in the following form:

    <db-project>:<subject-id>:<scan>

where `<db-project>` is the Database Project for the subject, `<subject-id>` is the subject's ID within the project, and `<scan>` specifies the scan (or scans) to process.

An example subject specification would look like:

    PipelineTest:100307:all

This would mean that you want to submit pipeline processing jobs for the subject with ID `100307` in the `PipelineTest` project. For some pipelines, the processing is done separately for each scan (e.g. rfMRI_REST1_RL would be processed separately from rfMRI_REST1_LR and from rfMRI_REST2_RL, etc.) In that case, you need to specify the scan for which to submit jobs. In the case of Structural Preprocessing, there is no separate processing done for each scan or scan type, so for the <scan> field, we just use the `all` indicator.

The `:` delimiter is required. Any line in the `subjects` file that starts with a `#` (specifically has the `#` in the first column) is a treated as a comment. Blank lines are also ignored.

To specify a group of subjects for which to submit jobs for Structural Preprocessing, include a line like the above for each subject for which you want to submit jobs.

## `StructuralPreprocessing.SetUp.sh` - specifying and configuring tools

This file contains `bash` code statements that will be `sourced` before the each processing job. This is where you would specify the paths to things such as:

* The version/installation of Connectome Workbench to use
* The version/installation of FSL to use
* The version/installation of FreeSurfer to use
* The version/installation of the HCP Pipeline Scripts to use

## `SubmitStructuralPreprocessingBatch.ini` - specifying job parameters

The `SubmitStructuralPreprocessingBatch.ini` file is used to specify things such as resource limits, the stage of processing to submit jobs for, and the name of the database resource in which to place results.

It takes the form of a standard [INI file](https://en.wikipedia.org/wiki/INI_file). It will primarily consist of key-value pairs that look like:

    key = value

For Structural Preprocessing, the relevant keys are:

`CleanOutputFirst`

This takes a boolean value (`True` or `False`) and determines whether an existing output resource in the XNAT database archive is removed before jobs are submitted. If the output resource is removed before processing begins, then if the processing fails (or fails to properly push its results into the database), then any previous results of running this pipeline will be lost.

`WalltimeLimitHours`

The processing job will be submitted with this value used as the walltime limit for the duration of the job. The value is specified in hours.

`VmemLimitGbs`

The processing job will be submitted with this value used as the virtual memory limit. The value is specified in GBs.

`ProcessingStage`

Indicates the stage of processing for which work should be done or jobs should be submitted. The possible values for this key are:

* `PREPARE_SCRIPTS` - Create the processing directory for this run in the build space and write the scripts in that directory that would be submitted as jobs to the scheduler. But do not submit any of the jobs. 

* `GET_DATA` - Prepare the scripts as above and submit a job to run the script that retrieves the input data for this processing and places it in the processing directory in the directory structure expected by the HCP Pipeline scripts (a.k.a. the "CinaB" structure).

* `PROCESS_DATA` - Prepare the scripts, submit the data retrieval job, and submit the job to actually run the Structural Preprocessing on the retrieved data.

* `CLEAN_DATA` - Prepare the scripts, submit the data retrieval job, submit the actual processing job, and submit a job to "clean" the data. "Cleaning" consists of removing any files from the "CinaB" directory structure that were neither modified nor newly created by the processing.

* `PUT_DATA` - Prepare scripts, retrieve data, do actual processing, clean the data, and submit a job to put the data into a session level resource for the subject.

`OutputResourceSuffix`

Used to create the name of the session level resource in which the data is placed in the database. In the case of Structural Preprocessing, even though the key indicates that this is the "suffix" for the output resource, it is actually used as the full name of the output resource. In the case of pipelines that are run independently on different scans (e.g. tfMRI_REST1_LR, tfMRI_REST1_RL, tfMRI_REST2_LR, and tfMRI_REST2_LR may be processes independently through Functional Preprocessing), this value would actually be the "suffix" (e.g. preproc) added to the end of the output resource name (e.g. tfMRI_REST1_LR_preproc, tfMRI_REST1_RL_preproc, tfMRI_REST2_LR_preproc, tfMRI_REST2_RL_preproc).

Notice that each of these key values belongs in a *section* of the the INI file. (See the section discussion in the Wikipedia artical [here](https://en.wikipedia.org/wiki/INI_file). In the case of this INI file, the sections correspond to subject IDs. Anything specified in the \[DEFAULT\] section.


## `SubmitStructuralPreprocessingBatch.logging.conf`

This file 
 
