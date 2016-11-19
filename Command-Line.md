MotionMeerkat can be run in command line. For those who installed the executable (windows)

For example to run the default video, but drawing red boxes for motion
```
main.exe --todraw
```

Will bypass the GUI.

For those cloning the git repo, and did not install the windows version, the main entry point is main.py. The same example:

```
python main.py --todraw
```

I highly recommend running the command line with the -u flag to flush the stderout and see the print statements as they run. 

```
python -u main.py --todraw
```

This way you will see the progress during long videos.

##Available arguments

Please note that to allow piping, the diagnostic plots will be saved, but not shown, when running from command line. The output plot will flash briefly as a side effect.  

###Optional Arguments and Default (given in parenthesis)

* -h, --help            show this help message and exit

* -- runtype  ("file"):  Batch or single file

* -- batchpool:  run directory of videos. runtype needs to be batch for this argument to be honored.

* -- inDEST  (**required**) path of single video

* -- fileD  (C:/MotionMeerkat/) output directory

* -- adapt: (False): Adaptive background averaging? Only honored for subMethod AccAvg (as of Version 1.8.5)

* -- accAvg (0.35): Fixed background averaging rate

* -- frameHIT (0.02): expected percentage of motion frames

* -- threshT (30): Threshold of movement

* -- minSIZE (0.3): Minimum size of contour

* -- burnin (0): Delay time

* -- scan (0): Skip X frames looking for motion

* -- frameSET (False): Set frame_rate?

* -- frame_rate: Frames per second of the video. Needs to be set in conjunction with previous argument.

* -- plotwatcher (False): Camera was a plotwatcher?

* -- set_ROI (False): Set region of interest?

* -- ROI_include: Set region of interest to 'include' or 'exclude' ('include'). This needs be set in conjunction with previous argument

* -- set_areacounter: "Highlight region for area count? (False)" 

* --makeVID: Designate output format: 'video', 'frames', 'both', 'none'

* --submethod: Detector accumulated averaging 'Acc' or mixture of Gaussian 'MOG' (Acc)

* -- moglearning: Learning rate of the MOG detector (0.15)

* -- mogvariance: Variance in MOG to select background" (16)                              

* -- windy: "Correct for wind be limiting the number of consecutive frames"

* --windy_min No more than 90% of frames can be returned in x number of minutes
## MotionMeerkat can be run in the cmd line

You can make a .bat script that shows how MotionMeerkat can be utilized in a pipeline or direct command line experience. For comfortable command line users, this will greatly reduce the amount of typing needed. I use python and call my arguments from there. [Here is an example file] https://github.com/bw4sz/OpenCV_HummingbirdsMotion/blob/master/MotionMeerkat/testing.py).

The beauty of this approach is one can specify a series of values (or a loop) to test optimal parameter spaces. 

You have two simple options to get this working.

1. Add the path of MotionMeerkat to your [Windows Path](http://www.computerhope.com/issues/ch000549.htm). The .exe is called main.exe. 

2. cd into the directory holding MotionMeerkat and directly call the exe (main.exe) as such:

`main.exe --inDEST C:/Users/Ben/Desktop/test.avi --fileD C:/MotionMeerkat`

In this example, i have supplied two arguments, the path to the file and the path to where output should be placed (see above). I have specified the values for each of those arguments. Everything else was held at the default.

### Tips

* Arguments do not need to be in quotes. To specify frames you need to do: makeVID=frames ***not*** makeVID='frames' 

* **True/False Arguments**: Instead of using the 'n'o or 'y'es syntax, please use the direct flags, so to set plotwatcher=True just set the flag --plotwatcher i.e main.exe --plotwatcher is all defaults but plotwatcher set to true!

* The parse_args() method allows long options to be abbreviated to a prefix, if the abbreviation is unambiguous (the prefix matches a unique option), such that threshT can be called --t and inDEST --i, but adapt cannot be --a because there is also accAVG that begins with the letter a. The parser will flag ambiguous usage.