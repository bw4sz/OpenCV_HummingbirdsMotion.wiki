## MotionMeerkat can be run in the cmd line

You can make a .bat script ([example here](https://github.com/bw4sz/OpenCV_HummingbirdsMotion/blob/master/cmdline.bat)) that shows how MotionMeerkat can be utilized in a pipeline or direct command line experience. For comfortable command line users, this will greatly reduce the amount of typing needed.

The beauty of this approach is one can specify a series of values (or a loop) to test optimal parameter spaces. 

You have two simple options to get this working.

1. Add the path of MotionMeerkat to your [Windows Path](http://www.computerhope.com/issues/ch000549.htm)
2. cd into the directory holding MotionMeerkat and directly call the exe (motion_dev.exe) as such:

`python motion_dev.exe --inDEST C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/PlotwatcherTest.tlv --fileD C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/

pause
`

In this example, i have supplied two arguments, inDest and file D (see below). I have specified the values for each of those arguments. In input location of the test file is C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/PlotwatcherTest.tlv and the output directory of jpegs should go to C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/. Everything else was held at the default. 

Please note that none of the --arguments are on seperate lines, its just an effect of the text editor.

##Available arguments
*All of the arguments on the in text prompt, but are all optional except: InDEST (file path to video) and fileD (output path of jpegs)

###Optional Arguments and Default (given in parenthesis)

*   -h, --help            show this help message and exit

*   --runtype  ("file"):  Batch or single file

*   --batchpool:  run directory of videos

*   --inDEST  (**required**) path of single video

*   --fileD  (**required**) output directory

*   --adapt: (False): Adaptive background averaging?

*   --accAvg (0.35): Fixed background averaging rate

*   --frameHIT (0.01): expected percentage of motion frames

*   --floorvalue (0.05): minimum background averaging

*   --threshT (50): Threshold of movement

*   --minSIZE (0.001): Minimum size of contour

*   --burnin (0): Delay time

*   --frameSET (False): Set frame_rate?

*   --plotwatcher (False): Camera was a plotwatcher?

*   --frame_rate: frames per second

*   --set_ROI (False): Set region of interest?

*   --ROI_include: Set region of interest to 'include' or 'exclude' ('include')

*   --makeVID: Designate output format: 'video', 'frames', 'both'