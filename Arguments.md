##Arguments
Additional options are shown is using selects 'y'. Defaults are in parenthesis, and are selected by hitting enter.

### 'batch' run or single 'file' (file)
  * If you have a directory of videos, type batch, if you are running one video, type file.

### Enter video input
  * If you are running a single file, enter the full path to the video. For example, every installation of MotionMeerkat comes with a sample test file; likely located here: 
C:/Program Files (x86)/MotionMeerkat/data/PlotwatcherTest.tlv

**Depending on your system you may need to be the file name in quotes" Most times you shouldn't use quotes, but if you have any special characters.** If you are getting file path does not exist, check this first.

### File Destination Folder (C:/MotionMeerkat)
 * The directory where the candidate motion jpegs are stored. It should be on a writeable directory, i.e in the C: or D: drive. Some users, depending on privacy settings, may experience trouble saving in their "My documents". Default set to C:/MotionMeerkat/

**If you are having trouble, try putting the file name in quotes!** It seems to be system specific.

### Threshold (30)
This threshold parameter provides a filter to remove small movements. It ranges from 0 (include all movement) to 255 (include no movement). In general, i find that slow moving objects (especially underwater) need lower thresholds, and faster (terrestrial) objects tend to be higher (100). It also depends on the complexity of the background. 

### Minimum motion contour size (0.2)
The smallest size of the contour box to be considered. Expressed in percentage of the total frame. For example, minSIZE=.1 says disregard any motion contour that has an area smaller than .1% of the frame. This filter helps removed small pixel movements. It should be increased slowly, see parameter recommendations. Higher values remove contour objects which do not meet the minimum size. Users often overdo this parameter.

**Advanced Options**

### Accumulated Averaging [Acc] or Mixture of Gaussian [MOG] background method? (ACC)

The motion detection approach compares each frame to a background image to determine if there are new objects. Users can select between two background methods, “Accumulated averaging” and “Mixture of Gaussian”. The mixture of gaussian approach is common in the computer vision literature (reviewed in (Bouwmans et al. 2013)), and the algorithm used for MotionMeerkat selects an optimized number of distributions for each pixel (Zivkovic & van der Heijden 2006).  For every pixel in a new frame, the current values are compared to a distribution of previous pixel values at that location in previous frames. If the current value is outside a specified variance of the background distributions, it is classified as foreground. The background distributions are updated over time to account for changes in illumination and camera shake. The user specifies the variance tolerance for rejecting background distributions and the length of history for the updating of background. 

. If the user’s goal is to find motion events, the adaptive accAvg with a high threshold will efficiency find the images with the greatest movement within the video. If the user’s goal is to find the series of images to describe the movement of an organism, the mixture of gaussian approach provides a smoother capture of animal movement. 

**If the scene is highly variables then mixture of gaussian will work best. It adapts much better than Accumulated Averaging.** I've left Accumulated averaging as the default, but its really a toss up depending on your video. Definitely try both.

** if user selects ACC**
### Accumulated averaging sensitivity (0.35):
The accAvg parameter controls the background image (see paper). This background image is created by calculating a running average of the recent frames to represent a new background state for each frame. The weight of more recent frames compared to older frames is set by the accumulated averaging parameter “accAVG” (cv2.accumlateWeighted, (Bradski 2000)). For each frame (src) added the background state, each pixel (x,y) is added to the previous background state. The accAvg parameter controls the degree to which more recent frames contribute more to the new background state (dst) (Eqn 1).

 **if user selects MOG**

* ### History of Frames for Gaussian (500)
The length of history for the updating of background. Higher values incorporate more information and update slower.

* ### Variance in MOG to select background? (16)
How different does the current value need to be than the background distributions to be considered foreground? The default value is 16, higher values make the detector less sensitive to movement. 

If adapt is y:

### Adapt the motion sensitivity based on hitrate (n): 
This is a 'y'es or 'n'o question asking whether you want to provide a expected hitrate. If 'y', MotionMeerkat will ask for the hitrate (below). Every 10min of video, MotionMeerkat will increase the sensitivity if it has less than the anticipated hitrate, and decrease the sensitivity if it has greater than expected hitrate. This is a very useful strategy, and can help set a guideline for the % of frames a user is willing to review. I suggest using this option, and provide a generous over estimate. This will protect in missing events, but also protect against runaway scenes with rapid background movements.

* ###"Expected percentage of frames with motion (decimal 0.01): 
This the ratio of frames expected to have motion events for adaptive averaging. Value expressed as a ratio, so 0.01 is 1% of frames. The software will attune sensitivity to this level.

* ### "Minimum allowed sensitivity (0.05):\n": 
Using adaptive accAvg, the sensitivity cannot be negative, and a minimum value is needed

###Burn In (0)
A delay in starting the motion detection. Often useful to ignore camera setup or deployment. Time is given in minutes. Frames are completely ignored, and are not included in output statistics. 

### Set frame rate in frames per second? (n)
The majority of cameras have encoded frame rates that are read directly by MotionMeerkat. However, i find that many users compress,alter, or otherwise save their video files in such a way that it breaks the metadata. To ensure best performance, please include the frame_rate of the camera setting. If 'n' MotionMeerkat will attempt to read metadata. 

### Does this video come from a plotwatcher camera (n)
Time-lapse cameras pose slightly different problems, and this popular product (http://day6outdoors.com/) has its own special settings. Depending on your use, it may be a good hardware option.

###Subsect the image by selecting a region of interest? (n) 
If you want MotionMeerkat to scan just one part of the image, enter 'y', and the first frame will appear. Drag a single rectangle across the desired area and click. Hit esc. The first image will appear in the cropped view. All motion outside the region of interest will be ignored.

###Downsample frame rate by scanning X frames (0)

This is an important consideration for any video. While we all love glossy video data taken at HD frame_rates(often 30 fps and higher), this is a ton of data! Indeed the entire point of motionMeerkat is that events of interest are rare. For this reason it is often extremely prudent to scan for motion by jumping frames, and then computing every frame once motion is found. The downsampling arguments takes in an integer for how many frames to skip. For example if i entered 5, MotionMeerkat would skip five frames for every 1 it analyzed. Once it found motion, it would analyze the next frame without skipping. This will greatly reduce computational time. 

This takes advantage of the fact that the vast majority of events occur in runs, where there will be many no motion frames, and suddenly motion frames all together. Of course, any events within the skip frames will be missed entirely. For example, if you had a frame rate of 30 frames per second, and you were skipping every 2 frames, any motion event that occurred at less than a 1/15 of a second would be missed (though i'd venture this is very few recognizable events). The user should be aware that this setting interacts with the other motion filters. By making the video more choppy (reducing the frame rate), the same events have MORE motion per frame. Therefore there will be on average more motion in the video. Consequently as you increase the number of frames skipped, one should (gently) increase the accAvg and/or the threshold for movement. The minSIZE should be much less effected.  
 
###"Subregion of interest to 'include' or 'exclude'? ('include')
Videos often have a single object that moves consistently throughout the stream. For example, underwater cameras often attract fish by using caged bait, which slowly drifts up and down. These known sources of motion can be excluded by setting a region to ignore. Simply use the **Subsect the image by selecting a region of interest? ('y'es or 'n'o)** feature, and then specify 'exclude'. The first window of the video will pop up, and the user can draw using **right click** a rectangle around the area to ignore. After drawing the rectangle, hit ESC to exit the screen. The resulting first frame, with the excluded area indicated with a white box, will flash briefly. Don't worry, the output image will still have the whole frame, but any movement inside the excluded area will be ignored!

*Update: This option only works if you select the top left corner first and then drag to bottom right.*

##"Highlight region for area count? (n)" 
If you want to have motion detection across the entire frame, but count the number of times an object is inside a certain portion of the frame. Default is 'n'o. If set to yes, only frames in that area will be output, along with a new counter 'area counter.csv' that gives the time stamp and the x,y coordinates. 

If you select this option, a small teal box will appear around your desired area anytime the object is within that area. Please let me know if you find this box helpful/annoying, it was suggested by a user. 

### Output images as 'frames', 'video' or 'both' ('frames') 
If both, At the end of the run MotionMeerkat will recombine all the jpegs into a single video file with the same frame rate. This was made by popular demand to interface with other video software like EventMeasure (SEAGIS). I'm still testing 'video' only, to delete the frames, let me know if there are issues with codecs and playing in other media players. The frames still need to be written to file. Please note that choosing video or both will add a bit of time as video is encoded. 

 

##Don't see a feature? Request it for version 2.0

https://github.com/bw4sz/OpenCV_HummingbirdsMotion/issues/6 