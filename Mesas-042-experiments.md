## Datasets and code to replicate experiments of Halodova et al: Adaptive image processing methods for outdoor autonomous vehicles ### 

In this section, we present how to execute scripts to replicate the experiments performed.

### Datasets and code to replicate adaptation experiments:

1. Download [datasets](https://drive.google.com/file/d/189QjHFC9h69DaxUFbrE-CR3aAQx3d-yu/view?usp=sharing) to some directory. 
1. Get the code, i.e. [experiments_2018_mesas_exposure branch](https://github.com/gestom/stroll_bearnav/tree/experiments_2018_mesas_exposure) branch from github.
1. Compile the code, source the workspace, run _roscore_.
1. Edit the script _process.sh_ in the directory _/stroll\_bearnav/mesas\_2018\_exposure/_. If you want to replicate all experiments, make sure that all _if_ statements are true, resp. `1 == 1`. These statements switch on or off the individual experiments described in the paper.
1. Go to the directory _/stroll\_bearnav_.
1. Execute the script _process.sh_, which is stored in a folder _/mesas\_2018\_exposure_. The first argument is the dataset directory. Make sure it is without the last slash. For example `./mesas_2018_exposure/process.sh ~/experiments-mesas-exposure`
1. Results (also graphs) can be found in the created folder _results_. 

### Datasets and code to replicate the prediction experiment:

1. Make sure that you run the relevant experiments from the previous section, especially that the "Summary map" is created (see the `./mesas_2018_exposure/process.sh`.
1. Get the code, i.e. [experiments_2018_mesas_exposure_predictions branch](https://github.com/gestom/stroll_bearnav/tree/experiments_2018_mesas_exposure_predictions) branch from github.
1. Compile the code and source the workspace.
1. Edit the `launch/evaluate-predictions.launch` to set a proper folder (the `temporal` folder with the 87 maps).
1. Go to the directory _/stroll\_bearnav_.
1. Execute `./mesas_2018_exposure/build_temporal_statistics.sh stat.txt` to build feature visibility statistics.
1. Execute `./mesas_2018_exposure/test_temporal_models.sh stat.txt` to build feature visibility statistics.
1. Copy the resulting `FreMen_X` files to the results folder.
1. Rerun the `./mesas_2018_exposure/evaluate.sh` script for the statistical tests and graph generation.

### Experiment setup overview

[![Cameleon navigation using the plastic, static and adaptive map](https://img.youtube.com/vi/50FNc7pGbxA/0.jpg)](https://www.youtube.com/watch?v=50FNc7pGbxA)

### References
1. L.Halodova, E.Dvorakova, F.Majer, J.Ulrich, T.Vintr, K.Kusumam, T.Krajnik: <b>[Adaptive image processing methods for outdoor autonomous vehicles.](papers/mesas042.pdf)</b> In Modelling and Simulation for Autonomous
Systems (MESAS), 2018, in review. [[bibtex](files/mesas042.bib)]