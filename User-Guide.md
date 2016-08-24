#Version 2.0

# Main Screen

## Input File or Folder
When you run MotionMeerkat a GUI will boot and allow the user to input settings. Please type your input file into the text box. If you are running a series of videos, supply the directory and MotionMeerkat will loop through all valid video files in the folder. Similarly for pictures, supply the directory, and MotionMeerkat will find valid picture file types. Remember that pictures need to named chronologically. All versions of MotionMeerkat come with a default file to test performance. Simply leave the input field as it is, and hit 'Run' to run all defaults.

MotionMeerkat will check if your path is valid. Once you have type a path, hit enter, or click anywhere else in the screen. If the path is invalid, the box will turn red. 

## Output Location
The output directory is where the frames of interest will be stored.

## Help
Will send you to this website.

## Submit Issue
Will send you to github issue tracker.

## How much background variation?
The slider changes the amount of background tolerance. Increasing the slider will make MotionMeerkat **less sensitive** to movements in the background, and reduce the number of frames returned. This is accomplished by varying the tolerance threshold in the mixture of Guassian detector. If you'd like more control over the parameter values, use the command line arguments.

The slide controls the mixture of Gaussion learning rate. The true value (hidden from the user) ranges from 0 (no learning) to 1. At 0, the background mask never changes. This is only appropriate for laboratory settings. In my experience, even very windy videos can be run with a learning rate of around 0.15. For underwater videos, a lower learning rate of 0.05 may be more appropriate. I would not suggest higher than 0.2, unless that is alot of background noise and your object moves very fast. As the learning rate increases, you run the risk of missing slow moving objects, and learning too fast, such that little changes become part of the background. For example, if the rate is too high, a twig moving will be caught as it **returns** to its original location. Want to learn more, [read here](http://www.ai.mit.edu/projects/vsam/Publications/stauffer_cvpr98_track.pdf).

## How quickly does your organism move?
The slider changes the speed of background updating. Increasing the slider will make MotionMeerkat **less sensitive** to abrupt changes in the background and reduce the number of frames returned. Be conservative.

## Minimum Object Size
The smallest size of the contour box to be considered. Expressed in percentage of the total frame. For example, minSIZE=.1 says disregard any motion contour that has an area smaller than .1 % of the frame. This filter helps removed small pixel movements. It should be increased slowly. Higher values remove contour objects which do not meet the minimum size. Users often overdo this parameter, increase slowly. This argument is ignored if 'Draw your object size on screen' is selected.

## Draw your object size on screen
The first frame of the video will appear after you press run. See Minimum Object Size.

## Crop area of motion detection
Videos often have a single object that moves consistently throughout the stream. For example, underwater cameras often attract fish by using caged bait, which slowly drifts up and down. These known sources of motion can be excluded by setting a region to ignore. The first window of the video will pop up, and the user can draw using **right click** a rectangle around the area to ignore. After drawing the rectangle, hit ESC to exit the screen. The resulting first frame, with the excluded area indicated with a white box, will flash briefly. Don't worry, the output image will still have the whole frame, but any movement inside the excluded area will be ignored! The first frame of the video will appear after you press run. If you are running a burn in (delay motion detection), the first frame is the first frame after the delay. It may take a moment to pop up.

Please note
* This option only works if you select the top left corner first and then drag to bottom right.
* Currently only the last box drawn is saved. 
* The entire frame will still be returned, but the detector will only look inside the area you selected.

## Run

Execute the video.

# Advanced Settings

### Accumulated Averaging [Acc] or Mixture of Gaussian [MOG] background method? (MOG)
If you have really choppy time lapse video, try acc averaging, but all future dev will be based on MOG and its superior accuracy and flexibility.[See here](http://docs.opencv.org/trunk/db/d5c/tutorial_py_bg_subtraction.html#gsc.tab=0)

For higher frame rates, MOG will be smoother, faster, and more consistent.

## Adapt (0.1)
This the ratio of frames expected to have motion events for adaptive averaging. Value expressed as a ratio, so 0.1 is 10% of frames. The software will reduce sensitivity if exceeds this level. 

## Delay Motion Detection - Burn In (0)

**Bug report Version 2.0** Burnin may fail:
https://github.com/bw4sz/OpenCV_HummingbirdsMotion/issues/32

A delay in starting the motion detection. Often useful to ignore camera setup or deployment. Time is given in minutes. Frames are completely ignored, and are not included in output statistics. 

## Draw red boxes to highlight motion? (n)
This is useful for debugging. The motion objects will be drawn with a red bounding box. 

## Scan (0 frames)
Downsample frame rate by scanning X frames (0) This is an important consideration for any video. While we all love glossy video data taken at HD frame_rates(often 30 fps and higher), this is a ton of data! Indeed the entire point of motionMeerkat is that events of interest are rare. For this reason it is often extremely prudent to scan for motion by jumping frames, and then computing every frame once motion is found. The downsampling arguments takes in an integer for how many frames to skip. For example if i entered 5, MotionMeerkat would skip five frames for every 1 it analyzed. Once it found motion, it would analyze the next frame without skipping. This will greatly reduce computational time. 

This takes advantage of the fact that the vast majority of events occur in runs, where there will be many no motion frames, and suddenly motion frames all together. Of course, any events within the skip frames will be missed entirely. For example, if you had a frame rate of 30 frames per second, and you were skipping every 2 frames, any motion event that occurred at less than a 1/15 of a second would be missed (though i'd venture this is very few recognizable events). The user should be aware that this setting interacts with the other motion filters. By making the video more choppy (reducing the frame rate), the same events have MORE motion per frame. Therefore there will be on average more motion in the video. Consequently as you increase the number of frames skipped, one should (gently) increase the motion sensitivity and minimum size.

* ### Eliminate frames with no neighbors within X seconds'? (10)
Eliminate transient motion objects. Post-processing looks at the distance among frames returned and removes frames whose closest neighbors are more than X seconds away. 

## Output images as 'frames', 'video' or 'both' ('frames') 
** Currently defunct ** :-1: The CODECS tend to fail and just write frames. If this is a larger issue for your workflow, please upvote here. https://github.com/bw4sz/OpenCV_HummingbirdsMotion/issues/31

If both, At the end of the run MotionMeerkat will recombine all the jpegs into a single video file with the same frame rate. This was made by popular demand to interface with other video software like EventMeasure (SEAGIS). I'm still testing 'video' only, to delete the frames, let me know if there are issues with codecs and playing in other media players. The frames still need to be written to file. Please note that choosing video or both will add a bit of time as video is encoded. 

# Getting Started

* Start by making a subclip of your desired target [using VLC](http://www.cnet.com/how-to/how-to-create-video-clips-in-vlc/). **Make your subclip representative of the entire video**. The MOG background detector learns from the first few frames (~60). If your object of interest exists in the first frame, this will cause very poor performance. Optimal subclips are 2 or 3 minutes, with your object of interest in one period. 
* Start conservative with the defaults. Most people complain they are returning too many images at first. This is by design, you want to tighten the settings once you know everything works.
* Start with draw_boxes on, this will allow you to see what is triggering movement. Look at the output frames, the red boxes are bounding box of the movement pixels. 
* Are those boxes far too small, such that they may capture wind? Raise the minimum size contour.  
* Is too much background motion being captured, like distant objects? Raise the accumulated averaging (accAvg parameter) or MOG learning rate.
* Are slow moving objects being captured? Raise the threshold parameter.
* Download [Fastpictureviewer](http://www.fastpictureviewer.com/) (free). Its a great program that helps you review frames at speed. I can review about 300 frames (the output of 12 hours of hummingbird observation) in about 8 minutes. 

