## Datasets and code to replicate experiments of Halodova et al: Adaptive image processing methods for outdoor autonomous vehicles ### 

In this section, we present how to execute scripts to replicate the experiments performed.

### Datasets and code to replicate adaptation experiments:

1. Download [datasets](https://drive.google.com/file/d/189QjHFC9h69DaxUFbrE-CR3aAQx3d-yu/view?usp=sharing) to some directory. 
1. Get the code, i.e. [experiments_2018_mesas_exposure_predictions branch](https://github.com/gestom/stroll_bearnav/tree/experiments_2018_mesas_exposure) branch from github.
1. Compile the code, source the workspace, run _roscore_.
1. Edit the script _process.sh_ in the directory _/stroll\_bearnav/mesas\_2018\_exposure/_. If you want to replicate all experiments, make sure that all _if_ statements are true, resp. `1 == 1`. These statements switch on or off the individual experiments described in the paper.
1. Go to the directory _/stroll\_bearnav_.
1. Execute the script _process.sh_, which is stored in a folder _/mesas\_2018\_exposure_. The first argument is the dataset directory. Make sure it is without the last slash. For example `./mesas_2018_exposure/process.sh ~/experiments-mesas-exposure`
1. Results (also graphs) can be found in the created folder _results_. 

### Datasets and code to replicate the prediction experiment:

1. Make sure that you run the relevant experiments from the previous section, especially that the "Summary map" is created (see the `./mesas_2018_exposure/process.sh`.
1. Download the relevant [datasets]() to some directory.
1. Get the code, i.e. [experiments_2018_mesas_exposure branch](https://github.com/gestom/stroll_bearnav/tree/experiments_2018_mesas_exposure_predictions) branch from github.
1. Compile the code and source the workspace.
1. Edit the script _process.sh_ in the directory _/stroll\_bearnav/mesas\_2018\_exposure/_. If you want to replicate all experiments, make sure that all _if_ statements are true, resp. `1 == 1`. These statements switch on or off the individual experiments described in the paper.
1. Go to the directory _/stroll\_bearnav_.
1. Execute the script _process.sh_, which is stored in a folder _/mesas\_2018\_exposure_. The first argument is the dataset directory. Make sure it is without the last slash. For example `./mesas_2018_exposure/process.sh ~/experiments-mesas-exposure`
1. Results (also graphs) can be found in the created folder _results_. 
