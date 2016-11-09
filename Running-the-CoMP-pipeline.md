## The configuration file

The configuration file specifies how the pipeline will run and must be specified in order to run the pipeline. It includes the locations of the raw data and processed data, as well as the steps the pipeline should take, i.e., turn off the various steps of the pipeline such as producing L1 output, performing the GBU analysis, or producing each individual type of L2 product.

See the file `config/comp.user.machine.flags.cfg` for documentation of each option available in the configuration file.


## Starting the pipeline

### The production pipeline

The production pipeline is run via a script in the root directory of the comp-pipeline repo that uses the default production configuration file. To run the pipeline, simply call it:

    $ comp_run_pipeline.sh

This script is called via a cron job to process the CoMP data.


### The development pipeline

The development pipeline is more flexible, as there are multiple configuration files that may be appropriate to use at any given time. The configuration files are named according to the pattern `comp.username.machinename.flags.cfg`. The username and machine name are automatically determine when running the pipeline, so only the `flags` must be specified. To run the pipeline as `user` on the machine `machine` using the configuration file in `config/comp.user.machine.flags.cfg`, simply call `make` as follows:

    $ make pipe FLAGS=.flags
