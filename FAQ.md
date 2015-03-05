Here i'll copy correspondence by email that i have with users to help share problems and solutions. Names have been replaced.

>The videos I want to use it on is to detect any fish in the open water column (see clip "Control"). I'm expecting >there to be very few fish which is why it would be extremely advantageous to use your software to save me days of >watching the footage. As you can see there are particles of detritus that are present in the water column. I was >wondering if you could suggest the best settings to use to pick up animal movement (see clip "mussel" for an >example of the fish that may be present) but to ignore these particles?

Hi User, 
You can adjust the minimum size parameter. Try both the ACC and MOG subtraction methods in advanced options. The more critical problem is that your camera isn't very well secured, so its bouncing up and down. It will take a bit of playing around to get your best settings because of this. Start with these small clips - maybe start  near accAvg=0.2 minsize = 0.3, threshold = 20, but pay attention to the parameter output log it will tell you 'why' each frame was skipped. 

***


##Interpreting the parameter log
*Here is an example of run that didn't go so well, we missed most of the desired movement*

    Run type: file
    Input file path: C:/Users/Ben/Desktop/Control.avi
    Output dir: C:\MotionMeerkat
    Adapt accAvg? False
    Threshold 20.0
    Minimum contour area: 0.3
    Burnin: 0
    Scan frames: 0
    Set ROI: exclude
    Area counter?: False
    Output type?: frames
    Total run time (min): 0.38 
    Average frames per second: 12.48 
    Thank you for using MotionMeerkat! 
    Candidate motion events: 1 
    Frames skipped due to AccAvg: 0 
  **Frames skipped due to Threshold: 246 **
    Frames skipped due to minSIZE: 36 
    Total frames in files: 283 
    Hitrate: 0.35 % 
    Exiting

I've bolded the most important output, 246 frames were skipped due to threshold. Its a good guess that the threshold is too high.
