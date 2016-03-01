Defaults are in parenthesis, and are selected by hitting enter.

### Batch' run, single video 'file' or folder of ordered 'pictures'? (file)
  * If you have a directory of videos, type batch, if you are running one video, type file.

### Enter video input
  * If you are running a single file, enter the full path to the video. For example, every installation of MotionMeerkat comes with a sample test file, hit enter when prompted and it will go to default (likely located here: C:/Program Files (x86)/MotionMeerkat/data/PlotwatcherTest.tlv)

If you are getting file path does not exist, check this special characters. File names with spaces, underscores, hyphens and other characters are likely to fail!

### File Destination Folder (C:/MotionMeerkat)
 * The directory where the candidate motion jpegs are stored. It should be on a writeable directory, i.e in the C: or D: drive. Some users, depending on privacy settings, may experience trouble saving in their "My documents". Default set to C:/MotionMeerkat/

### 'Auto' mode or 'manual'. Auto mode will define settings based on video properties. Manual mode allows greater flexibility. (auto)

***
# Auto mode:

In auto mode the program picks the parameter values based on your response. For example, if i have a windy video of a flower, and i'm waiting for large butterflies, i know that my target object is fairly large, the background will be quite variable, and my object moves moderately slowly. You can communicate this information to the program by answering the questions below. The user picks from among a range of possibilities. 

* How much background variation {eg. wind, waves, debris} do you expect in your video?
From 0 {no movement, eg. underwater} to 5 {extreme movement, eg. windy trees}: (2)

* How quickly does your organism move? From 0 {slowly, eg. fish} to 5 {quickly, eg. flying insects} (2)

* "'Draw' or 'enter' the expected size of your smallest object of interest? (enter)
If draw, the first image will pop up and the user should drag from top left to bottom right by right clicking and holding. Hit esc when complete. This is the expected size of smallest object in the frame. Objects with area less than this will be ignored. Parameter is adjusted for high frame rate videos. If enter, user will be prompted to enter the expected size in decimals. See 'Minimum motion contour size (0.3)' in manual mode.

* Would you like to set a region of interest to crop based on expected location [ie. flower, nest, bait] (y)
If y the first image will pop up and the user should drag frmo top left to bottom right of the cropping box by clicking and holding right mouse click. Movements outside this area will be ignored. 

***
# Manual Mode

### Sensitivity to background movement, ranging from 0 [very sensitive] to 1.
Recommended between 0.05 for still videos and 0.2 for windy videos
As learning rate increases, fewer frames will be returned (0.15)

In place of changing the length of history, the learning rate controls the speed at which the background updates. Ranges from 0 (no learning) to 1. At 0, the background mask never changes. This is only appropriate for laboratory settings. In my experience, even very windy videos can be run with a learning rate of around 0.15. For underwater videos, a lower learning rate of 0.05 may be more appropriate. I would not suggest higher than 0.2, unless that is alot of background noise and your object moves very fast. As the learning rate increases, you run the risk of missing slow moving objects, and learning too fast, such that little changes become part of the background. For example, if the rate is too high, a twig moving will be caught as it **returns** to its original location. Want to learn more, [read here](http://www.ai.mit.edu/projects/vsam/Publications/stauffer_cvpr98_track.pdf).

### Background threshold.
Motion objects more similar in color to background (such as night or underwater) need a lower threshold. Increase to reduce wind error. (16)
How different does the current value need to be than the background distributions to be considered foreground? The default value is 16, higher values make the detector less sensitive to movement. 

### Minimum motion contour size (0.3)
The smallest size of the contour box to be considered. Expressed in percentage of the total frame. For example, minSIZE=.1 says disregard any motion contour that has an area smaller than .1 % of the frame. This filter helps removed small pixel movements. It should be increased slowly, see parameter recommendations. Higher values remove contour objects which do not meet the minimum size. Users often overdo this parameter, increase slowly.

## Advanced Options

### Adapt the motion sensitivity based on video properties?(y)     

### Expected percentage of frames with motion (decimal 0.1): 
This the ratio of frames expected to have motion events for adaptive averaging. Value expressed as a ratio, so 0.1 is 10% of frames. The software will reduce sensitivity if exceeds this level. Only shows if the previous argument is yes.

### Accumulated Averaging [Acc] or Mixture of Gaussian [MOG] background method? (MOG)
If you have really choppy time lapse video, try acc averaging, but all future dev will be based on MOG and its superior accuracy and flexibility.[See here](http://docs.opencv.org/trunk/db/d5c/tutorial_py_bg_subtraction.html#gsc.tab=0)

For higher frame rates, MOG will be smoother, faster, and more consistent.

**If user selects ACC**
***

* ### Accumulated averaging sensitivity (0.35):
The accAvg parameter controls the background image (see paper). This background image is created by calculating a running average of the recent frames to represent a new background state for each frame. The weight of more recent frames compared to older frames is set by the accumulated averaging parameter “accAVG” (cv2.accumlateWeighted, (Bradski 2000)). For each frame (src) added the background state, each pixel (x,y) is added to the previous background state. The accAvg parameter controls the degree to which more recent frames contribute more to the new background state (dst) (Eqn 1).

### Threshold (30)
This threshold parameter provides a filter to remove small movements. It ranges from 0 (include all movement) to 255 (include no movement). In general, i find that slow moving objects (especially underwater) need lower thresholds (eg. 10), and faster (terrestrial) objects tend to be higher (eg. 100). It also depends on the complexity of the background. 


***

**If user selects MOG**
***

* ### History of Frames for Gaussian (500) *Deprecated*
The length of history for the updating of background. Higher values incorporate more information and update slower.




***

* ### Ignore frames in the first X minutes to allow MOG to smoothly initialize. (0)
The MOG detector adaptively learns during about the background. In videos with low frame rates, there is relatively little time to learn before movement occurs. This often causes the first minute of frames to be more likely to be returned. This argument ignores these frames. The default waits no seconds before returning frames. 

* ### Cap the number of consecutive frames to reduce wind?
Set to allow following argument.

* ### Eliminate frames with no neighbors within X seconds'? (10)
Eliminate transient motion objects. Post-processing looks at the distance among frames returned and removes frames whose closest neighbors are more than X seconds away. 

* ### If more than 90% of consecutive frames in X minutes are returned, delete frames (3).
This caps the number of consecutive frames that can be returned. At the end of the run, the program looks at the series of frames and eliminates minutes of returns that have more than 90% of the frames returned to file. This should help reduce wind in egregious scenarios. Use cautiously!

### Subsect the image by selecting a region of interest? (n) 
If you want MotionMeerkat to scan just one part of the image, enter 'y', and the first frame will appear. Drag a single rectangle across the desired area and click. Hit esc. The first image will appear in the cropped view. All motion outside the region of interest will be ignored.
 
###"Subregion of interest to 'include' or 'exclude'? ('include')
Videos often have a single object that moves consistently throughout the stream. For example, underwater cameras often attract fish by using caged bait, which slowly drifts up and down. These known sources of motion can be excluded by setting a region to ignore. Simply use the **Subsect the image by selecting a region of interest? ('y'es or 'n'o)** feature, and then specify 'exclude'. The first window of the video will pop up, and the user can draw using **right click** a rectangle around the area to ignore. After drawing the rectangle, hit ESC to exit the screen. The resulting first frame, with the excluded area indicated with a white box, will flash briefly. Don't worry, the output image will still have the whole frame, but any movement inside the excluded area will be ignored!

*This option only works if you select the top left corner first and then drag to bottom right.*

###Burn In (0)
A delay in starting the motion detection. Often useful to ignore camera setup or deployment. Time is given in minutes. Frames are completely ignored, and are not included in output statistics. 

### Draw red boxes to highlight motion? (n)
This is useful for debugging. The motion objects will be drawn with a red bounding box. 

### Set frame rate in frames per second? (n)
The majority of cameras have encoded frame rates that are read directly by MotionMeerkat. However, i find that many users compress,alter, or otherwise save their video files in such a way that it breaks the metadata. To ensure best performance, please include the frame_rate of the camera setting. If 'n' MotionMeerkat will attempt to read metadata. 

###Downsample frame rate by scanning X frames (0)

This is an important consideration for any video. While we all love glossy video data taken at HD frame_rates(often 30 fps and higher), this is a ton of data! Indeed the entire point of motionMeerkat is that events of interest are rare. For this reason it is often extremely prudent to scan for motion by jumping frames, and then computing every frame once motion is found. The downsampling arguments takes in an integer for how many frames to skip. For example if i entered 5, MotionMeerkat would skip five frames for every 1 it analyzed. Once it found motion, it would analyze the next frame without skipping. This will greatly reduce computational time. 

This takes advantage of the fact that the vast majority of events occur in runs, where there will be many no motion frames, and suddenly motion frames all together. Of course, any events within the skip frames will be missed entirely. For example, if you had a frame rate of 30 frames per second, and you were skipping every 2 frames, any motion event that occurred at less than a 1/15 of a second would be missed (though i'd venture this is very few recognizable events). The user should be aware that this setting interacts with the other motion filters. By making the video more choppy (reducing the frame rate), the same events have MORE motion per frame. Therefore there will be on average more motion in the video. Consequently as you increase the number of frames skipped, one should (gently) increase the accAvg and/or the threshold for movement. The minSIZE should be much less effected.  

### Highlight region for area count? (n)
If you want to have motion detection across the entire frame, but count the number of times an object is inside a certain portion of the frame. Default is 'n'o. If set to yes, only frames in that area will be output, along with a new counter 'area counter.csv' that gives the time stamp and the x,y coordinates. 

If you select this option, a small teal box will appear around your desired area anytime the object is within that area. Please let me know if you find this box helpful/annoying, it was suggested by a user. 

### Output images as 'frames', 'video' or 'both' ('frames') 
If both, At the end of the run MotionMeerkat will recombine all the jpegs into a single video file with the same frame rate. This was made by popular demand to interface with other video software like EventMeasure (SEAGIS). I'm still testing 'video' only, to delete the frames, let me know if there are issues with codecs and playing in other media players. The frames still need to be written to file. Please note that choosing video or both will add a bit of time as video is encoded. 


##Don't see a feature? Request it for version 2.0

https://github.com/bw4sz/OpenCV_HummingbirdsMotion/issues/6 