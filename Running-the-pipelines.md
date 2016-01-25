Once a new analysis is created from the web pages (primary or secondary) an entry is added in the job_list table. 

A python script (script/HTSflowSubmitter2.py) launched by the user extract from this table all analyses will read this file, create a job script in the user output directory and launch the job. This script takes as argument the path to the HTS flow config file. 

**Technical note:** the list of jobs to run is extracted from the database. Each time the script run a lock file (.lock) is created in the user directory and removed before the end of the script. The run script will skip everything if the lock file already exists.
