Welcome to the comic_dust wiki!

COMICS is the mid-infrared camera and spectrometer on the Subaru telescope. As of yet, there is no "streamlined" pipeline for reducing data taken with COMICS. There is a toolbox, so to speak, but it is a bit cumbersome to use.
Basically, in order to use any of the data taken by COMICS, one must very carefully follow the "Subaru/COMICS Data Reduction Cookbook". It helps also to have a friend who has gone through the steps before.

In an effort to make this knowledge somewhat less "closed", I have made this github repository and wiki. To be clear:

What I am doing:

     *Processing the Subaru/COMICS data using the manual and recommended software
     *Gathering feedback from an expert who has processed COMICS data before
     *Keeping notes of my progress in a publicly available repository
     *Keeping a "master list" of the line-by-commands that I am using
     *Reducing data for a particular observation, of IRAS18434-0242

What I am not doing:

     *Developing a pipeline
     *Making an example script that can be blindly applied to any COMICS data set
     *Writing new utilities to replace the currently available toolkit

What needs to be done, for the sake of COMICS's impact on society:

     *Developing a proper pipeline
     *Fully translating the documentation, and the comments in the 'rbin' source-code: