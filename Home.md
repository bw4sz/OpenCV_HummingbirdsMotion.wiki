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

