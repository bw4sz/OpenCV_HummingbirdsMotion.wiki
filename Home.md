# Welcome to MotionMeerkat!

![](https://github.com/bw4sz/OpenCV_HummingbirdsMotion/blob/master/thumbnail.ico)

### What is MotionMeerkat?

MotionMeerkat is an open source tool designed to find candidate motion events inside video streams.It also provides basic semantic information about objects including time stamp and x,y coordinates within the frame. The user then reviews the output frames for organisms of interest. I strongly recommend [free version of fastpictureviewer](http://www.fastpictureviewer.com/) to quickly score frames.

### Where can I download MotionMeerkat?
http://benweinstein.weebly.com/motionmeerkat.html
MotionMeerkat is a python executable for windows. Source code can be run from this github repository, see installation instructions in the Readme. 

### How does MotionMeerkat work? 

MotionMeerkat uses the opencv and ffmpeg python libraries to detect motion using foreground detection followed by contour analysis. For more examples type opencv motion into youtube! Lots of cool uses out there.

### What does MotionMeerkat not do?

The program is not a miracle. If you cannot see your organism in the image, it will not find it. If your organism does not move, MotionMeerkat will not find it. Additional features in the computer vision realm, such as segmentation counting and multi-object tracking could be a added in new versions. If you have ideas about features you'd like to see, let me know:

https://github.com/bw4sz/OpenCV_HummingbirdsMotion/issues/6

### How should I cite MotionMeerkat?
Weinstein, B. G. (2015), MotionMeerkat: integrating motion video detection and ecological monitoring. Methods in Ecology and Evolution, 6: 357–362. doi: 10.1111/2041-210X.12320

### Where can I get a test video?
All installation of MotionMeerkat come with a very short test video, and be found: 
C:\Program Files (x86)\MotionMeerkat\data

A much larger test video (2.4 GB) is available [here](https://www.dropbox.com/s/g8ridf9h9aj14d5/130710AA.TLV) 

Both of these videos come from a plotwatcher time lapse camera and should be set to 'y' (yes) in that option. 

To review output frames, i highly suggest the free download, [fastpictureviewer](http://www.fastpictureviewer.com/).