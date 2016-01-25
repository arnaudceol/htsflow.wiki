# Requirements:

Htsflow necessitate:
* a mysql server to run the database
* an apache server with PHP enable to run the website
* a linux system to run the pipelines. Several additional programs are needed:
* Several linux command line applications: xargs, pigz, find



# Preparation

The source code is available from https://github.com/arnaudceol/htsflow

It is divided into the following directory:

* **web**: the HTS flow website.
* **pipeline**: all scripts necessary to run the pipelines.
* **scripts**: additional scripts used for instance to launch jobs or update the database.
* **doc**: documentation.
* **conf**: the configuration files.
* **installation**: script to install the database and the third party binaries and libraries.


Before to start, it is necessary to choose where will be installed the different parts of HTS flow (web site, pipeline, scripts, input/output files).

It is possible to choose a single or different directories, which should be defined in the configuration file **htsflow.ini** available in the **conf** directory. We use a structure with brackets to be able to reuse any variable.

For instance if we define:
`HTSFLOW_HOME=/home/htsflow and HTSFLOW_INPUT = [HTSFLOW_HOME]/data/` then `HTSFLOW_INPUT will be interpreted as /home/htsflow/data/.`


# Install the website:

You should have an Apache server with PHP installed and running. Copy the “web” directory to htdocs directory of the Apache server and rename it as you wish (for instance htsflow). 
Edit  the file config.php and set up the variable $conf.

# Install the database

The website and pipelines rely on a Mysql database. The access to this database is configured in a db.ini file available in the conf/ directory. The name and place for this file is parameterizable in the htsflow.conf file.

You first need to create the htsflow database:

`echo “create database htsflowdb” | mysql`

Then import the model and functions:

`mysql htsflowdb  < installation/sql/create/create_htsflowdb.sql`


You can use different user, hostname and database name. In this case the database configuration file (by default **conf/db.ini**) should be updated accordingly.

# Binaries and libraries
Genomic tools and libraries are often updated and we recommend to use versions on which HTS flow has been tested in order to ensure the stability of the pipeline and the reproducibility of the results.

For this reason, we download and build each software and library in a HTS flow folder. This is done with the script **installation/software.sh**

# Other scripts
* scripts/HTSflowSubmitter.py: access the database and launch the pipelines for all the analysis created by the user. This script takes as parameter the path to the configuration file.
* scripts/CheckForUpdatesInLIMS2.py: if you are using the SMITH Lims, you can use this script to import automatically the samples into HTSflow.
Both scripts can be added to a cron table in order to run automatically.
