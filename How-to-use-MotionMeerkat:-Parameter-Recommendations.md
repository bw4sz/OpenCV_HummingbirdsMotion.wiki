#Getting Started

* Start by making a subclip of your desired target [using VLC](http://www.cnet.com/how-to/how-to-create-video-clips-in-vlc/). **Make your subclip representative of the entire video**. The MOG background detector learns from the first few frames (~60). If your object of interest exists in the first frame, this will cause very poor performance. Optimal subclips are 2 or 3 minutes, with your object of interest in one period. 
* Start conservative with the defaults. Most people complain they are returning too many images at first. This is by design, you want to tighten the settings once you know everything works.
* Start with draw_boxes on, this will allow you to see what is triggering movement. Look at the output frames, the red boxes are bounding box of the movement pixels. 
* Are those boxes far too small, such that they may capture wind? Raise the minimum size contour.  
* Is too much background motion being captured, like distant objects? Raise the accumulated averaging (accAvg parameter) or MOG learning rate.
* Are slow moving objects being captured? Raise the threshold parameter.
* Download [Fastpictureviewer](http://www.fastpictureviewer.com/) (free). Its a great program that helps you review frames at speed. I can review about 300 frames (the output of 12 hours of hummingbird observation) in about 8 minutes. 

## Do you have very long videos?

If you have day long time lapse videos, the background changes alot, and it can be difficult to set a single value that works for the entire day. Under the advanced settings there is an adapt feature which allows you to set a desired hitrate. This is the % of frames returned in a 10 minute period. So if you set initial values and a hitrate of 5%, and in the first ten minutes there is a 10% return, it will make things more conservative, 2% in the next 10 minutes? It will make things more liberal. Its not perfect, but it keeps things from getting out of control.
