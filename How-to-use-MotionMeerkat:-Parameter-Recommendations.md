#Getting Started

* Start by making a subclip of your desired target [using VLC](http://www.cnet.com/how-to/how-to-create-video-clips-in-vlc/)
* Start conservative with the defaults. Most people complain they are returning too many images at first. This is by design, you want to tighten the settings once you know everything works. Look at the output frames, the red boxes are the movement pixels. 
* Are those boxes far too small, such that they may capture wind? Raise the minimum size contour.  
* Is too much background motion being captured, like distant objects? Raise the accumulated averaging (accAvg parameter).
* Are slow moving objects being captured? Raise the threshold parameter.

## Do you have very long videos?

If you have day long time lapse videos, the background changes alot, and it can be difficult to set a single value that works for the entire day. Under the advanced settings there is an adapt feature which allows you to set a desired hitrate. This is the % of frames returned in a 10 minute period. So if you set initial values and a hitrate of 5%, and in the first ten minutes there is a 10% return, it will make things more conservative, 2% in the next 10 minutes? It will make things more liberal. Its not perfect, but it keeps things from getting out of control.


* Please note that the MOG background subtraction method [more info](http://docs.opencv.org/trunk/db/d5c/tutorial_py_bg_subtraction.html#gsc.tab=0) is temporarily broken. I am looking for workarounds. 