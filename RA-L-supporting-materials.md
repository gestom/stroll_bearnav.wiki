## Version
Version used for our RA-L paper is from the 30th April 2017. 

## Experiments

### Proof of concept
To evaluate that the system can correct position errors, we have taught the CAMELEON platform a closed path in the outdoor environment in the Czech Technical University campus.

<img src="https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/pics/Campus_proof.png" width="540">


To demonstrate the interplay between the path profile and vision-based correction, we let the robot autonomously drive using these combinations:Vision-only, Path profile-only, and their combination. For the first two combinations the robot diverged from the taught path. For their combination we wanted to check if the robot can correct position errors that arise during navigation, we put the robot ~1.5m away from the taught path. Reasoning for this is that combination of vision and path profile information allows the robot to suppress the error, unlike when the robot uses the information separately. Figure 1 shows the position error convergence or divergence based on what the robot uses for autonomous drive.

<img src="https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/pics/error.png" width="320">


### Position error model verification