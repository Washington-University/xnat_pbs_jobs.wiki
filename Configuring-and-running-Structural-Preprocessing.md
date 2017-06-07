In your `XNAT_PBS_JOB_CONTROL` directory (i.e. the path specified in the `XNAT_PBS_JOB_CONTROL` environment variable, there are several files that are used to control the submission process for the Structural Preprocessing pipeline. These files are:

* `SubmitStructuralPreprocessingBatch.ini` 
   - Used to specify job submittal parameters such as the stage of processing to complete, the name of the output resource to create with the results, the resource limits for the processing job, etc.
* `SubmitStructuralPreprocessingBatch.logging.conf`
   - Used to configure how much logging or debugging information is presented to you during job submissions.
* `SubmitStructuralPreprocessingBatch.subjects`
   - Used to specify the subjects for which to submit pipeline processing jobs
* `StructuralPreprocessing.SetUp.sh`
   - Contains environment variable settings and any other set up tasks that must be done before each submitted pipeline processing job can be run.

Of these files, the `subjects` file is the one you'll be editing most often.

## Specifying subjects to process

The `SubmitStructuralPreprocessingBatch.subjects` file contains a list of subjects for which to submit Structural Preprocessing pipeline jobs. The subjects are listed, one per line, in the following form:

    <db-project>:<subject-id>:<scan>





## Step : Validate/Modify your `SubmitStructuralPreprocessingBatch.ini` file

XNAT_PBS_JOBS_CONTROL