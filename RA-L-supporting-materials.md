## Version
The software version used for the experiments in paper RA-L 17-0862 is from the 30th April 2017 (commit 0f2a2009ee309af6b008523d7d4d7265808efc60)

## Experiments

### Proof of concept (Section 4B of RA-L 17-0862)

To evaluate that the system can correct position errors, we have taught the CAMELEON platform a closed path at the yard of the Charles Square CTU campus.

![Robot path in the proof-of-concept experiment](https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/pics/Campus_proof.png)

To demonstrate the interplay between the path profile and vision-based correction, we let the robot autonomously drive using vision and local maps only, then using only odometric info, and both of these combinations. When using only vision or only odometry, the robot diverged from the taught path. Since we hypothesised that the combination of odometric information and vision can suppress position errors, we put the robot ~1.5m away from the taught path and let it traverse the path repeatedly. The results are reported in the paper. 

### Position error model verification (Section 4C of RA-L 17-0862)

The indoor experiments compare the real system behaviour with the model. We used the MMP-5 robot platform equipped with a circular marker, which allows tracking of the robot position. The platform has no odometric system and is equipped with a low resolution, uncalibrated camera. In the first trial, we guided the robot along an oval-shaped path. Then, we displaced the robot 1~m away from the path start and let it autonomously drive 20 times while recording its position with the circular marker. Figure 2 shows the robot trajectory, which slowly converges to the mapped path.

<img src="https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/pics/indoor_0_paths.png" width="360">

The robot tracking is shown in video 1.

The vision and feature matching are shown in image 1.

<img src="https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/navigation_matches_zenger.png" width="240">

Figure 2 shows the convergence of the robot position during the autonomous traversals. 

<img src="https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/pics/indoor_0_error.png" width="420">

The error evolution confirms the mathematical model presented in the paper. On the straight segments, the position error stabilises and it starts to diminish once again when the robot traverses the semi-circular path segments.
The rosbags for repeatability of this trial are available at [Google disc](https://drive.google.com/drive/folders/0Bzbx1Szog6IKRkU3TGFSQmoxRWs).

In the second trial, we guided the robot along an eight-shaped path, and let it traverse the path 19 times. For this experiment, we also used the MMP-5 robot platform equipped with a marker. The figures 3 shows the convergence of the robot traversed path to the taught path.

<img src="https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/pics/indoor_1_paths.png" width="420">

Figure 4 shows the change of position error based on traversed loops.
  
<img src="https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/pics/indoor_1_error.png" width="460">

This trial was performed in a larger hall which means that the average distance of landmarks is bigger. The difference in distance causes slower convergence of the robot trajectory. Furthermore, the start and end of the taught path are not the same, therefore the robot starts with an error during subsequent path traversals. The Figure 3 shows that the first part of the repeated path is slightly displaced from the taught one. 

Similarly to the first trial, the error evolution shows the error reduction is slower during traversal of the straight segments of the taught path than in the semi-circular path segments. The robot reliably traversed over 700 m, reducing the initial ∼1 m position error below ∼0.1 m.

### System robustness

This experiment demonstrates the ability of the system to deal with uneven terrain and variable illumination. For this experiment, we use the CAMELEON platform. There are three trials in this experiment that have the same path at Hostibejk hill near Prague but they differ in daytime. One is performed during the day the others during the night. For the first trial, we created the map in a clear sky weather and let the robot autonomously drive one month later during a cloudy day. In the second trial, we attached a 4000-lumen searchlight to the robot. During the night, the trial was free of any artificial light. For the third trial, the environment changed because at this time the path was partially illuminated because three of the local street lamps were repaired in the meantime. For all three trials, we displaced the robot by 1.5m and let it traverse 7 times. The robotic platform with imperfect odometry, and equipped with an uncalibrated camera working in low-visibility conditions reliably traversed over 1.2 km, reducing the initial position error to ∼0.2–0.3 m. Figure 5 depicts the position error change over traversed loops.

 <img src="https://raw.githubusercontent.com/wiki/gestom/stroll_bearnav/pics/outdoor_0_error.png" width="460">

Rosbags for day and trials are available at [Google disc](https://drive.google.com/drive/folders/0Bzbx1Szog6IKSGpZSEZiWDdKNmc).
