## The configuration file

The configuration file specifies how the pipeline will run and must be specified in order to run the pipeline. It includes the locations of the raw data and processed data, as well as the steps the pipeline should take, i.e., turn off the various steps of the pipeline such as producing L1 output, performing the GBU analysis, or producing each individual type of L2 product.

The configuration file is broken into several section of related options. See the file `config/comp.user.machine.flags.cfg` for documentation of each option available in the configuration file, including whether it has a default value if it is not specified.

The "processing" section is particularly important because it specifies the location of the raw data and the directory for storing the processed output.

    [processing]
    # The parent directory of the datedir directories containing the raw data files.
    raw_basedir      : /hao/export1/Data/CoMP/raw
    # The parent directory of the datedir top-level processing directories.
    process_basedir  : /hao/export1/Data/CoMP/process
    # The list of wavelengths to process, i.e., 1074, 1079, and/or 1083.
    wavelengths      : [1074, 1079, 1083]
    # By default, all datedirs are processed. Specify the date pattern using *, ?,
    # multiple options such as {0,1,2}, and ranges such as [0-5] to filter the days
    # processed. Default: *
    date_pattern     : 2016*


## Starting the pipeline

### The production pipeline

The production pipeline is run via a script in the root directory of the comp-pipeline repo which uses the default production configuration file. To run the pipeline, simply call the script:

    $ comp_run_pipeline.sh

This is the script used by the cron job to process the CoMP data.


### The development pipeline

Running the development pipeline is more flexible, as there are multiple configuration files that may be appropriate to use at any given time. The configuration files are named according to the pattern `comp.username.machinename.flags.cfg`. The username and machine name are automatically determine when running the pipeline, so only the `flags` must be specified. To run the pipeline as `user` on the machine `machine` using the configuration file in `config/comp.user.machine.flags.cfg`, simply call `make` as follows:

    $ make pipe FLAGS=.flags
