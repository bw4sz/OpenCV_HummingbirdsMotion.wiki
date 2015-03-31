# When in doubt, redownload first!

MotionMeerkat is an evolving tool and i'm fielding and fixing bug reports all the time.
If you having an error, **please report it**. Click on issues and leave me a note, let me know what parameter settings we used and what the error report is. Thanks!

Hi all,

I've received a number of emails from MotionMeerkat users, here i can help people work through some common errors.

*Please*, make sure you have the latest version installed. I am updating all the time, and continue to make changes and tweak defaults. 


# Common Errors

Open CL error:

Version 1.5.1: Released 9/5/2014: MotionMeerkat was ported to the new OpenCV3 library. Two known warnings including: "Failure to include opencl runtime" are known, but performance does not appear effected. 

This seems to only effect older laptops. Please let me know otherwise!

If you are running on an older machine, there are two options. Use the pre Opencv3 version of MotionMeerkat here, move to a desktop computer, or wait for the soon to be released hosted web service through Iplant. This last option is currently in development, email me if you are interested and should be ready soon. 

* The most common error is that the file path does not exist. 

Depending on your exact operating system setup, you may need to change \ to / slashes. Try this first!


* For videos that have been altered or compressed, you may get alot of red text with errors like:

decode_slice_header error and missing reference picture or [h264 @ 035366e0] no frame!
 *This is a side error and does not effect motion detection.*


* Access is denied

Depending on your Windows settings, you may not have write access to your "My Documents" save on C:/ drive to be sure, outside the user folder.

**MotionMeerkat will stay open briefly after the run is done and report run statistics. These stats, as well as the log file of the time of each frame, is available in the folder where the output is stored.**

**Command Line
The most common mistake is not invoking the system arguement to make motion_dev.exe available. Another common error is to not use quotes when supplying a file name, this cause the C:/MotionMeerkat to be read as two seperate words, use "C:\MotionMeerkat\"

**Video Writing

The video writing feature was an addition requested by users wanting to interface with other programs such as EventMeasure. It still has a couple small issues. The frame rates don't seem to be well matched, such that the  output frame rate is faster than the input. Since most of this is used in a frame by frame setting either way, and that most video players can slow down the image, this has not been a high priority for debugging, but please let me know if it poses a problem and i'll have another look at it. It seems especially pronounced on DIY cameras that lack any metadata. To manipulate the video frame rate, one can say set rate = true in the input arguments and then set a new frame rate as an output, which should effect the video. Please note that the statistics may be a bit off during the run (trivial), and that it may take a bit of testing to get your desired frame rate. 

__If your output video is empty and you know that you are getting back frames, try manually setting the frame rate to 1 or 2 frames per second__

I believe what is happening is the video is being played back so fast you don't see it by the time its loaded. 