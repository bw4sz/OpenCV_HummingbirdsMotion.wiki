## MotionMeerkat can be run in the cmd line

Every installation of MotionMeerkat comes with a .bat script that shows how MotionMeerkat can be utilized in a pipeline or direct command line experience. For comfortable command line users, this will greatly reduce the amount of typing needed.

You have two options.

1. Add the path of MotionMeerkat to your [Windows Path](http://www.computerhope.com/issues/ch000549.htm)
2. cd into the directory holding MotionMeerkat and directly call the exe (motion_dev.exe) as such:

`python motion_dev.exe --inDEST C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/PlotwatcherTest.tlv --fileD C:/Users/Jorge/Documents/OpenCV_HummingbirdsMotion/testing/

pause
`

Please note that none of the --arguments are on seperate lines, its just an effect of the text editor.

##Available arguments
*All of the arguments on the in text prompt, but are all optional except: InDEST (file path to video) and fileD (output path of jpegs)

###Optional Arguments and Default (given in parenthesis)

`
optional arguments:

  -h, --help            show this help message and exit
  --runtype RUNTYPE     Batch or single file
  --batchpool BATCHPOOL
                        run directory of videos
  --inDEST INDEST       path of single video
  --fileD FILED         output directory
  --adapt ADAPT         Adaptive background averaging
  --accAvg ACCAVG       Fixed background averaging rate
  --frameHIT FRAMEHIT   expected percentage of motion frames
  --floorvalue FLOORVALUE
                        minimum background averaging
  --threshT THRESHT     Threshold of movement
  --minSIZE MINSIZE     Minimum size of contour
  --burnin BURNIN       Delay time
  --frameSET FRAMESET   Set frame_rate?
  --plotwatcher         Camera was a plotwatcher?
  --frame_rate FRAME_RATE
                        frames per second
  --set_ROI SET_ROI     Set region of interest?
`