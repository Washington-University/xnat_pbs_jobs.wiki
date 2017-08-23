In your `XNAT_PBS_JOB_CONTROL` directory (i.e. the path specified in the `XNAT_PBS_JOB_CONTROL` environment variable) there are several files that are used to control the submission process for the Structural Preprocessing pipeline. If you do not have the `XNAT_PBS_JOB_CONTROL` environment variable set and/or haven't installed the XNAT_PBS_JOBS tools and the XNAT_PBS_JOB_CONTROL files, please see [Setting up to run CCF Pipeline Processing on the WUSTL CHPC Cluster](https://github.com/Washington-University/xnat_pbs_jobs/wiki/Setting-up-to-run-CCF-Pipeline-Processing-on-the-WUSTL-CHPC-Cluster)

The control files used are:

* `SubmitStructuralPreprocessingBatch.ini` 
   - Used to specify job submission parameters such as:
     + the stage of processing to complete (e.g. `PREPARE_SCRIPTS`, `GET_DATA`, `PROCESS_DATA`, `CLEAN_DATA`, 
       `PUT_DATA`, or `CHECK_DATA`)
     + the name of the output resource to create with the results (e.g. `Structural_preproc`)
     + the resource limits for the processing job (e.g. Walltime limit, Memory Limit)
* `SubmitStructuralPreprocessingBatch.logging.conf`
   - Used to configure how much logging or debugging information is presented to you during job submissions.
* `SubmitStructuralPreprocessingBatch.subjects`
   - Used to specify the subjects for which to submit pipeline processing jobs when using the *SubmitStructuralPreprocessingBatch* application
* `StructuralPreprocessing.SetUp.sh`
   - Contains environment variable settings and any other set up tasks that must be done before each 
     submitted pipeline processing job can be run.
* `StructuralPreprocessingControl.subjects`
   - Used to specify the list of subject to work with (submit jobs, check status, etc.) when using the
     *StructuralPreprocessingControl* application

Of these files, the `.subjects` files are the ones you'll likely be editing the most.

## `SubmitStructuralPreprocessingBatch.subjects` - Specifying subjects for which to submit jobs using the *SubmitStructuralPreprocessingBatch* application

The `SubmitStructuralPreprocessingBatch.subjects` file contains a list of subjects for which to submit Structural Preprocessing pipeline jobs. The subjects are listed, one per line, in the following form:

    <db-project>:<subject-id>:<classifier>:<scan-spec>

where `<db-project>` is the Database Project for the subject, `<subject-id>` is the subject's ID within the project, `<classifier>` is the session classifier (e.g. `3T` or `V1_MR`) and `<scan-spec>` specifies the scan (or scans) to process.

An example subject specification would look like:

    testproject:HCA6018857:V1_MR:all

This would mean that you want to submit pipeline processing jobs for the session classified as the `V1_MR` session for the subject with ID `HCA6018857` in the `testprojectt` project. For some pipelines, the processing is done separately for each scan (e.g. rfMRI_REST1_RL would be processed separately from rfMRI_REST1_LR and separately from rfMRI_REST2_RL, etc.) In that case, you would need to specify the scan for which to submit jobs. In the case of Structural Preprocessing, there is no separate processing done for each scan or scan type, so for the <scan> field, we just use the `all` indicator.

The `:` delimiter is required. Any line in the `subjects` file that starts with a `#` (specifically has the `#` in the first column) is a treated as a comment. Blank lines are also ignored.

To specify a group of subjects for which to submit jobs for Structural Preprocessing, include a line like the above for each subject for which you want to submit jobs.

## `StructuralPreprocessingControl.subjects`

This file takes the same basic form as the `SubmitStructuralPreprocessingBatch.subjects` file described above. The difference is that these subjects will be used by the *StructuralPreprocessingControl* application. When using the *StructuralPreprocessingControl* application, you will be able to see the status of all subjects listed in this file with regard to running structural preprocessing. Note: The *StructuralPreprocessingControl* application allows you to open a specified subject list file. So you could simply open the `SubmitStructuralPreprocessingBatch.subjects` file in this application. But you'll probably want to keep the file specifying subjects to submit in batches separate from the file specifying subjects to work with in the control application.

## `StructuralPreprocessing.SetUp.sh` - specifying and configuring tools

This file contains `bash` statements that will be `sourced` before the each processing job. This is where you would specify the paths to things such as:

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

* `CHECK_DATA` - Run the post-processing script that validates the structural preprocessing output. This "check data" script also adds to the output resource a file indicating whether the structural preprocessing has been validated as successfully complete and a file documenting what checks were done to determine if the structural preprocessing was successfully completed.

Note that these processing stages are an ordered list. This means that if you specify, for example, that processing should proceed through the `CLEAN_DATA` phase, all previous phases (`PREPARE_SCRIPTS`, `GET_DATA`, and `PROCESS_DATA`) will be run in sequence before the `CLEAN_DATA` phase.

`OutputResourceSuffix`

Used to create the name of the session level resource in which the data is placed in the database. In the case of Structural Preprocessing, even though the key indicates that this is the "suffix" for the output resource, it is actually used as the full name of the output resource. In the case of pipelines that are run independently on different scans (e.g. tfMRI_REST1_LR, tfMRI_REST1_RL, tfMRI_REST2_LR, and tfMRI_REST2_LR may be processes independently through Functional Preprocessing), this value would actually be the "suffix" (e.g. preproc) added to the end of the output resource name (e.g. tfMRI_REST1_LR_preproc, tfMRI_REST1_RL_preproc, tfMRI_REST2_LR_preproc, tfMRI_REST2_RL_preproc).

Notice that each of these key values belongs in a *section* of the the INI file. (See the section discussion in the Wikipedia artical [here](https://en.wikipedia.org/wiki/INI_file). In the case of this INI file, the sections correspond to subject IDs. Anything specified in the `[DEFAULT]` section applies across subject IDs. But if, for example, a particular subject (say subject 100307) requires a higher walltime limit for this processing, that can be specified in a separate section of the INI file that looks something like:

    [100307]
    WalltimeLimitHours = 900

## `SubmitStructuralPreprocessingBatch.logging.conf` - logging configuration file.

This file would primarily be used by a developer trying to debug the `SubmitStructuralPreprocessingBatch.py` application. Properly setting values in this file requires understanding the Python 3 standard logging mechanism. It's beyond the scope of this documentation to cover configuration of that logging mechanism.

# Submitting Jobs using the *SubmitStructuralPreprocessingBatch* application

To submit processing jobs for Structural Preprocessing first edit your `${XNAT_PBS_JOBS_CONTROL}/SubmitStructuralPreprocessingBatch.subjects` file to reflect the subjects/sessions for which you want to submit jobs. Then issue the following commands:

    $ cd ${XNAT_PBS_JOBS}
    $ cd StructuralPreprocessing
    $ ./SubmitStructuralPreprocessingBatch.sh

When prompted, enter your _database_ username and password (e.g. your ConnectomeDB username and password or your IntraDB username and password.)

The program will report as it reads the configuration file and reads the file specifying the subjects for which to submit jobs. Then it will report information about each subject for which it submits jobs. Submitting the jobs for one subject will look something like:

    $ ./SubmitStructuralPreprocessingBatch.sh
    DB Username: tbbrown
    DB Password: 
    Retrieving subject list from: /home/tbbrown/pipeline_tools/xnat_pbs_jobs_control/SubjectStructuralPreprocessingBatch.subjects
    Reading configuration from file: /home/tbbrown/pipeline_tools/xnat_pbs_jobs_control/SubmitStructuralPreprocessingBatch.ini
    -----
            Submitting StructuralPreprocessing jobs for:
                           project: PipelineTest

    SubmitStructuralPreprocessingBatch - INFO -                 subject: 100307
    SubmitStructuralPreprocessingBatch - INFO -              put_server: http://db-shadow6.nrg.mir:8080
    SubmitStructuralPreprocessingBatch - INFO -      clean_output_first: False
    SubmitStructuralPreprocessingBatch - INFO -        processing_stage: ProcessingStage.PUT_DATA
    SubmitStructuralPreprocessingBatch - INFO -      walltime_limit_hrs: 24
    SubmitStructuralPreprocessingBatch - INFO -          vmem_limit_gbs: 32
    SubmitStructuralPreprocessingBatch - INFO -  output_resource_suffix: Structural_preproc
    SubmitStructuralPreprocessingBatch - INFO - -----
    $ 

To check on the status of the submitted jobs, use the `qstat` command similar to the following: 

    $ qstat -u $USER

    mgt2.cluster: 
                                                                                      Req'd    Req'd       Elap
    Job ID                  Username    Queue    Jobname          SessID  NDS   TSK   Memory   Time    S   Time
    ----------------------- ----------- -------- ---------------- ------ ----- ------ ------ --------- - ---------
    2983285.mgt2.cluster    tbbrown     HCPput   100307.Structura    --      1      1    4gb  04:00:00 Q       --
    2983286.mgt2.cluster    tbbrown     pe1_24H  100307.Structura    --      1      1   32gb  24:00:00 H       --
    2983287.mgt2.cluster    tbbrown     pe1_4H   100307.Structura    --      1      1    4gb  04:00:00 H       --
    2983288.mgt2.cluster    tbbrown     HCPput   100307.Structura    --      1      1   12gb  04:00:00 H       --                       
    $ 

The first job in the list above (with job ID `2983285.mgt2.cluster` or abbreviated as just `2983285`) is the "get data" job. The second job in the list (`2983286`) is the job the does actual processing, the "processing" job. The third job in the list (`2983287`) is the "clean data" job. Finally, the fourth job in the list (`2983288`) is the "put data" job.

Common status values (shown under the `S` heading) are:

* Q - queued. The job is ready to run and in the queue waiting the run. The job scheduler has not yet assigned resources to the job (processing node, memory, etc.) and started it running.
* R - running. The job has been assigned resources and is currently running.
* C - complete or completing. The job has finished but has not yet been removed from `qstat`s records.
* H - held. The job is in the queue, but cannot run because a condition has been placed upon it that it must wait for in order to be allowed to be run. Typically, this condition is that it must wait for another job to successfully complete. 

In the example shown above, the "get data" job is ready to run, but not yet running; the "processing" job is held because it is waiting for the "get data" job to successfully complete; the "clean data" job is held because it is waiting for the "processing" job to successfully complete; and the "put data" job is held because it is waiting for the "clean data" job to successfully complete.

You can get more information about a particular job by using the Job ID in a `qstat -f <job-id>` command like:

    $ qstat -f 2983286


