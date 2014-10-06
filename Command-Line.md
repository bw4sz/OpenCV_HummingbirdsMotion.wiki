## MotionMeerkat can be run in the cmd line

You can make a .bat script that shows how MotionMeerkat can be utilized in a pipeline or direct command line experience. For comfortable command line users, this will greatly reduce the amount of typing needed.

The beauty of this approach is one can specify a series of values (or a loop) to test optimal parameter spaces. 

You have two simple options to get this working.

1. Add the path of MotionMeerkat to your [Windows Path](http://www.computerhope.com/issues/ch000549.htm)
2. cd into the directory holding MotionMeerkat and directly call the exe (motion_dev.exe) as such:

`motion_dev.exe --inDEST "C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/PlotwatcherTest.tlv"" --fileD "C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/"`

In this example, i have supplied two arguments, inDest and file D (see below). I have specified the values for each of those arguments. In input location of the test file is C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/PlotwatcherTest.tlv and the output directory of jpegs should go to C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/. Everything else was held at the default. Please note that none of the --arguments are on separate lines, its just an effect of the text editor.

### Tips

* Besides the file paths, Arguments do not need to be in quotes. To specify frames you need to do: makeVID=frames ***not*** makeVID='frames' 

* **True/False Arguments**: Instead of using the 'n'o or 'y'es syntax, please use the direct flags, so to set plotwatcher=True just set the flag --plotwatcher i.e motion_dev.exe --plotwatcher is all defaults but plotwatcher set to true!

* The parse_args() method allows long options to be abbreviated to a prefix, if the abbreviation is unambiguous (the prefix matches a unique option), such that threshT can be called --t and inDEST --i, but adapt cannot be --a because there is also accAVG that begins with the letter a. The parse will flag ambiguous usage.

##Available arguments
*All of the arguments on the in text prompt, 

###Optional Arguments and Default (given in parenthesis)

*   -h, --help            show this help message and exit

*   --runtype  ("file"):  Batch or single file

*   --batchpool:  run directory of videos

*   --inDEST  (**required**) path of single video

*   --fileD  (C:/MotionMeerkat/) output directory

*   --adapt: (False): Adaptive background averaging?

*   --accAvg (0.35): Fixed background averaging rate

*   --frameHIT (0.01): expected percentage of motion frames

*   --floorvalue (0.05): minimum background averaging

*   --threshT (30): Threshold of movement

*   --minSIZE (0.15): Minimum size of contour

*   --burnin (0): Delay time

*   --scan (0): Skip X frames looking for motion

*   --frameSET (False): Set frame_rate?

*   --plotwatcher (False): Camera was a plotwatcher?

*   --frame_rate: frames per second

*   --set_ROI (False): Set region of interest?

*   --ROI_include: Set region of interest to 'include' or 'exclude' ('include')

*   -- set_areacounter: "Highlight region for area count? (False)" 

*   --makeVID: Designate output format: 'video', 'frames', 'both'

*  -- submethod: Detector accumulated averaging 'Acc' or mixture of Gaussian 'MOG' (Acc)

* -- moghistory: Length of history for MOG background detector (1000)

* --mogvariance: "Variance in MOG to select background" (16)                              

