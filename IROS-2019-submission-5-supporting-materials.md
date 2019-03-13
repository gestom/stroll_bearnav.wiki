### Datasets and code to replicate experiments of Krajnik et al.: Predictive and adaptive maps for long-term visual navigation in changing environments

In this section, we present how to execute scripts to replicate the experiments performed.

1. Download [datasets](https://drive.google.com/file/d/1vd0Hb73At258dDB6ugNKfAY7DrjzpDia/view?usp=sharing) to some directory. 
1. Get the code, i.e. [iros_2019_pred_ada_map](https://github.com/gestom/stroll_bearnav/tree/iros_2019_pred_ada_map) branch from github.
1. Compile the code, source the workspace, run _roscore_.
1. Edit the script _process.sh_ in the directory _/iros\_2019\_pred\_ada_map_. If you want to replicate all experiments, make sure that all _if_ statements are true, resp. `1 == 1`. These statements switch on or off the individual experiments described in the paper.
1. Go to the directory _/stroll\_bearnav_.
1. Execute the script _process.sh_, which is stored in a folder _/iros\_2019\_pred\_ada_map_. The first argument is the dataset directory. Make sure it is without the last slash. For example `./iros_2019_pred_ada_map/process.sh ~/datasets`
1. Results (also graphs) can be found in the created folder _results_. 

### Example of plastic, static and adaptive map performance

[![Cameleon navigation using the plastic, static and adaptive map](https://img.youtube.com/vi/50FNc7pGbxA/0.jpg)](https://www.youtube.com/watch?v=50FNc7pGbxA)