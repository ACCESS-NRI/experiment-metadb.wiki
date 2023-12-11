# Run Summary database
The yaml generated from [run_summary script](https://github.com/aekiss/run_summary) for an experiment is stored in a MongoDB database named [**EXPERIMENTS**](https://cloud.mongodb.com/v2/649b87482811883c50893e94#/metrics/replicaSet/649b87be3f07d95c00a6ac27/explorer/EXPERIMENTS) deployed on mongo atlas. Following are the collections in EXPERIMENT db:

**run_summary**: contains the info for each of the experiment
 _id = a MongoDB id assigned to each document in the collection. Used to uniquely identify each experiment 
 diag = reference for job_diag collection
 namelist = reference for namelist collection
 config = reference for job_config collection
 env = reference for job_env collection
 manifest_exec = reference for job_manifest_exec collection# Run Summary database
The yaml generated from [run_summary script](https://github.com/aekiss/run_summary) for an experiment is stored in a MongoDB database named [**EXPERIMENTS**](https://cloud.mongodb.com/v2/649b87482811883c50893e94#/metrics/replicaSet/649b87be3f07d95c00a6ac27/explorer/EXPERIMENTS) deployed on mongo atlas. Following are the collections in EXPERIMENT db:

**run_summary**: contains the info for each of the experiment
 _id = a MongoDB id assigned to each document in the collection. Used to uniquely identify each experiment 
 diag = reference for job_diag collection
 namelist = reference for namelist collection
 config = reference for job_config collection
 env = reference for job_env collection
 manifest_exec = reference for job_manifest_exec collection
 manifest_input = reference for job_manifest_input collection
 contact = extracted from "contact" field present "metadat.yaml" field of the last run for an experiment
 created = extracted from "created" field present "metadat.yaml" field of the last run for an experiment
 description = extracted from "description" field present "metadata.yaml" field of the last run for an experiment

**pbs_job**: contains info of each pbs run for an experiment
_id = a MongoDB assigned id
pbs_job_id = the id of each run from the yaml file.
run_summary = reference from the run_summary collection, the experiment to which this run belongs. This field is added to this collection to get the info of all the run for an experiment from a single find query. 
timestamp = an embedded document storing the values of "MOM_time_stamp.out" for each run. Fields:
    end_time: extracted from Model end time
    run_length_in_days: extracted from Model run length (days)
    run_length_in_seconds: extracted from Model run length (s)
    start_time: extracted from Model start time
    timestamp_file: extracted from Time stamp file
pbs_logs = a schemaless embedded document containing fields extracted from "PBS log" for each run
routine = reference to the collection routine_list containing the routine runtime for each routine
git_diff = embedded document extracted from "git diff"
git_log = embedded document extracted from "git log"
payu = an embedded document storing the values of "job.yaml" for each run. Fields:
    job_payu.control_dir = extracted from "PAYU_CONTROL_DIR"
    job_payu.current_run = extracted from "PAYU_CURRENT_RUN"
    job_payu.finish_time = extracted from "PAYU_FINISH_TIME"
    job_payu.job_status = extracted from "PAYU_JOB_STATUS"
    job_payu.n_runs = extracted from "PAYU_N_RUNS"
    job_payu.path = extracted from "PAYU_PATH"
    job_payu.run_id = extracted from "PAYU_RUN_ID"
    job_payu.start_time = extracted from "PAYU_START_TIME"
    job_payu.wall_time_in_sec =  extracted from "PAYU_WALLTIME"
manifest_restart = reference to the job_manifest_restart collection
file_path = reference to the job_file_path collection
storage_in_gb = extracted from "Output path GiB" present in "storage" field

routine, manisest_restart, file_path are created as separate collection instead of embedded document because these information won't be accessed very frequently with the pbs_run details or through run_summary. Hence separate collection will reduce the size of this collection and the payload when using Data API to access it.


 manifest_input = reference for job_manifest_input collection
 contact = extracted from "contact" field present "metadat.yaml" field of the last run for an experiment
 created = extracted from "created" field present "metadat.yaml" field of the last run for an experiment
 description = extracted from "description" field present "metadata.yaml" field of the last run for an experiment

**pbs_job**: contains info of each pbs run for an experiment
_id = a MongoDB assigned id
pbs_job_id = the id of each run from the yaml file.
run_summary = reference from the run_summary collection, the experiment to which this run belongs. This field is added to this collection to get the info of all the run for an experiment from a single find query. 
timestamp = an embedded document storing the values of "MOM_time_stamp.out" for each run. Fields:
    end_time: extracted from Model end time
    run_length_in_days: extracted from Model run length (days)
    run_length_in_seconds: extracted from Model run length (s)
    start_time: extracted from Model start time
    timestamp_file: extracted from Time stamp file
pbs_logs = a schemaless embedded document containing fields extracted from "PBS log" for each run
routine = reference to the collection routine_list containing the routine runtime for each routine
git_diff = embedded document extracted from "git diff"
git_log = embedded document extracted from "git log"
payu = an embedded document storing the values of "job.yaml" for each run. Fields:
    job_payu.control_dir = extracted from "PAYU_CONTROL_DIR"
    job_payu.current_run = extracted from "PAYU_CURRENT_RUN"
    job_payu.finish_time = extracted from "PAYU_FINISH_TIME"
    job_payu.job_status = extracted from "PAYU_JOB_STATUS"
    job_payu.n_runs = extracted from "PAYU_N_RUNS"
    job_payu.path = extracted from "PAYU_PATH"
    job_payu.run_id = extracted from "PAYU_RUN_ID"
    job_payu.start_time = extracted from "PAYU_START_TIME"
    job_payu.wall_time_in_sec =  extracted from "PAYU_WALLTIME"
manifest_restart = reference to the job_manifest_restart collection
file_path = reference to the job_file_path collection
storage_in_gb = extracted from "Output path GiB" present in "storage" field

routine, manifest_restart, file_path are created as separate collection instead of embedded document because these information won't be accessed very frequently with the pbs_run details or through run_summary. Hence separate collection will reduce the size of this collection and the payload when using Data API to access it.

**routine_list**: contains a routine_timing array extracted from access-om2.out, where each element of the array is a dict containing - name(name of routine), grain, pemax, pemin, tavg, tfrac, tmax, tmin, tstd.

**job_manifest_restart**: a schemaless document containing fields extracted from "manifests/restart.yaml" for each run

**job_file_path**: extracted from field "paths"
archive_output = extracted from "Archive output path"
archive_path = extracted from "Archive path"
control_path = extracted from "Control path"
output_path = extracted from "Output path"
restart_path = extracted from "Restart path"
sync_output_path = extracted from "Sync path"
sync_path = extracted from "Sync path"

job_diag, namelist, job_config, job_manifest_exec, job_manifest_input, job_env are all schemaless collections and contains a field "change_in_job" which track how the which track the values added, deleted or modified as compared to the first run of the experiment. "change_in_job" is a dict with pbs_run id as key and a dict as value.  These collections are referenced in run_summary instead of pbs_job because a single document in these collection contains info of all the run for an experiment. These are created as separate collection (instead of embedded document) to reduce the size of this collection and the payload when using Data API to access it.



