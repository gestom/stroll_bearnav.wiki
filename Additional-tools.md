### Datasets annotation

1. Get the code, i.e. [master branch](https://github.com/gestom/stroll_bearnav/tree/master) from github.
1. Compile the code, source the workspace, run _roscore_.
1. Run node _tester\_image\_extractor_. The first argument is the dataset directory. The second argument is the prefix of reference images, i.e. the learnt map. The third argument is the prefix of view images, i.e. maps from autonomous traversals. For example `rosrun stroll_bearnav tester_image_extractor /datasets A000 A179`
1. Move the bottom image so that it completely overlaps the map image. Use _right_ and _left_ arrows. You can also change the display style by _space_. By _enter_ save the images shift and go to the next pair of images. If you are not sure how the view image should be shifted, use _backspace_ to continue to the next pair. 10000 is added to this unsure pair shift. By _esc_ you can anytime end annotation without saving. 
1.  After the successful finish the file with suffix _\_annotation.txt_ can be found in the same folder as dataset. 
