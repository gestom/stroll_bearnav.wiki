### Experiments ### 

In this section, we present how to execute scripts to replicate performed experiments. 

1. Download datasets to some directory. 
2. Edit the script _process.sh_ in the directory _/stroll\_bearnav/mesas\_2018\_exposure/_. If you want to replicate all experiments, make sure that all if statements are true, resp. `1 == 1`. 
3. Change used extractor in files _tester.cpp_ and _autoRemapTest.cpp_ in folder _/stroll\_bearnav/src/_. In method `main` edit `configureFeatures(3,2)`. The first number means a detector method, the second a descriptor. 
* 1 - agast/brief
* 2 - surf/surf
* 3 - upsurf
4. Recompile the project and source the workspace.
5. Go to the directory _/stroll\_bearnav_.
6. Execute the script _process.sh_, which is stored in a folder _/mesas\_2018\_exposure_. The first argument is the dataset directory. Make sure it is without the last slash. For example `./mesas_2018_exposure/process.sh ~/experiments-mesas-exposure`
7. Results (also graphs) can be found in the created folder _results_. 