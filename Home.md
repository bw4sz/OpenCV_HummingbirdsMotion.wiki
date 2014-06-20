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

