# Welcome to MotionMeerkat!

![](https://raw.githubusercontent.com/bw4sz/OpenCV_HummingbirdsMotion/master/Bisque_Dev/public/little_thumbnail.bmp)

## What is MotionMeerkat?

MotionMeerkat is an open source tool designed to find candidate motion events inside video streams.

## Who should use MotionMeerkat?

Anyone! This tool was made for terrestrial and marine ecologists who are sick of reviewing hours of video data.

## Where can I download MotionMeerkat?
http://benweinstein.weebly.com/motionmeerkat.html
MotionMeerkat is a python executable for windows. Source code can be run from this github repository, see installation instructions in the Readme. 

## How does MotionMeerkat work? 

MotionMeerkat uses the opencv and ffmpeg python libraries to detect motion using foreground detection. For more examples type opencv motion into youtube! Lots of cool uses out there.

## What does MotionMeerkat not do?

The program is not a miracle. If you cannot see your organism in the image, it will not find it. If your organism does not move, MotionMeerkat will not find it. Additional features in the computer vision realm, such as segmentation counting and object tracking could be a added in new versions. If you have ideas about features you'd like to see, let me know:

https://github.com/bw4sz/OpenCV_HummingbirdsMotion/issues/6

#How to use MotionMeerkat

## Parameters
### 'batch' run or single 'file'
  * If you have a directory of videos, type 'batch', if you are running one video type 'file'

### Enter Video input
  * If you are running a single file, enter the full path to the video. Convert all \ slashes to / slashes in path name. For example, every installation of MotionMeerkat comes with a sample test file; likely located here: 
C:/Program Files (x86)/MotionMeerkat/data/PlotwatcherTest.tlv

### File Destination Folder
 * The directory where the candidate motion jpegs are stored. It should be on a writeable directory, i.e in the C: or D: drive. Some users, depending on privacy settings, may experience trouble saving in their "My documents".

### Adapt the motion sensitivity based on hitrate: 
This is a 'y'es or 'n'o question asking whether you want to provide a expected hitrate. If 'y', MotionMeerkat will ask for the hitrate (below). Every 10min of video, MotionMeerkat will increase the sensitivity if it has less than the anticipated hitrate, and decrease the sensitivity if it has greater than expected hitrate. This is a very useful strategy, and can help set a guideline for the % of frames a user is willing to review. I suggest using this option, and provide a generous over estimate. This will protect in missing events, but also protect against runaway scenes with rapid background movements.

### Accumulated averaging sensitivity (0.35):
The accAvg parameter controls the background image (see paper). This background image is created by calculating a running average of the recent frames to represent a new background state for each frame. The weight of more recent frames compared to older frames is set by the accumulated averaging parameter “accAVG” (cv2.accumlateWeighted, (Bradski 2000)). For each frame (src) added the background state, each pixel (x,y) is added to the previous background state. The accAvg parameter controls the degree to which more recent frames contribute more to the new background state (dst) (Eqn 1).

### Threshold (50)
This threshold parameter provides a filter to remove small movements. It ranges from 0 (include all movement) to 255 (include no movement)

### Minimum motion contour size (0.001)
This filter helps removed small pixel movements. It should be increased slowly, see parameter recommendations below. Higher values remove contour objects which do not meet the minimum size. 

###Burn In (0)
A delay in starting the motion detection. Often useful to ignore camera setup or deployement. Time is given in minutes. Frames are completely ignored, and are not included in output statistics. 

### Set frame rate in frames per second ('y'es or 'n'o)
The majority of cameras have encoded frame rates that are read directly by MotionMeerkat. However, i find that many users compress,alter, or otherwise save their video files in such a way that it breaks the metadata. To ensure best performance, please include the frame_rate of the camera setting. If 'n' MotionMeerkat will attempt to read metadata. 

### Does this video come from a plotwatcher camera
Time-lapse cameras pose slightly different problems, and this popular product (http://day6outdoors.com/) has its own special settings. Depending on your use, it may be a good hardware option.

###Subsect the image by selecting a region of interest? ('y'es or 'n'o) 
If you want MotionMeerkat to scan just one part of the image, enter 'y', and the first frame will appear. Drag a single rectangle across the desired area and click. Hit esc. The first image will appear in the cropped view. All motion outside the region of interest will be ignored.

# Parameter Recommendations
For each video, motion detection is a combination of background averaging, thresholding and minimum size. Due to the wide use of video technology, it is not possible to declare an optimal set of parameters for all use cases. 

* When selecting an accAvg value, user should balance the variable nature of the background (increased accAvg) with time investment to review false positive frames (decreased accAvg). In the test videos, an adaptive averaging setting of 0.35 was appropriate for most backgrounds. 
* When selecting a threshold value, the user should consider the speed of movement of their target organisms. A threshold of 50 was sufficient to capture birds, fish, and sharks, but very slow moving animals may be missed. For example, during the underwater bait cam (Table 1), a large crab entered and remained in the frame for 5 minutes. At higher threshold levels, the crab began to dissolve into the background because it moved slowly compared to the background. 
* Increasing frame rate of a camera will also affect the threshold parameter. There will be more movement in the same scene at 25 fps as compared to 60 fps. In general, users should not automatically choose the highest resolution, since there are many more frames per motion events. The minimum size of contours was held constant at 0.001% of the frame across all images. Users should increase this parameter cautiously, remembering that at high frame rates, only portions of the animal may move each frame, and therefore the minimum size of the movement contour is not analogous to the minimum size of the desired target. 

##Don't see a feature? Request it for version 2.0

https://github.com/bw4sz/OpenCV_HummingbirdsMotion/issues/6 


# Common Errors
* The most common error is that the file path does not exist. Remember to change the slashes!

Paths should look like this:
C:/Users/Ben/Documents/OpenCV_HummingbirdsMotion/testing/plotwatcherTest.tlv

For videos that have been altered or compressed, you may get alot of red text with errors like:

decode_slice_header error and missing reference picture. This is a side error and does not effect motion detection.

* Access is denied

Depending on your Windows settings, you may not have write access to your "My Documents" save on C:/ drive to be sure, outside the user folder.

*

