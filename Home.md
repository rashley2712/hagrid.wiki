# Welcome to the `hagrid` wiki!

Here you will find instructions on how to install and use the `hagrid` image processing utility that was designed to find Halpha nebulosities for use in determining pointing for the WEAVE, the new wide-field fibre-fed spectroscopy facility for the prime focus of the 4.2m William Herschel Telescope.

You can find the most recent presentation discussing the aims and the status of the project by visiting [WEAVE-IPHAS project status](http://tinyurl.com/weaveiphas). There is also a presentation that summarises the aims and progress of the project that was presented at the WEAVE All-Hands meeting in Cambridge, December 2016.  [WEAVE hagrid presentation](http://tinyurl.com/weavehagrid)

# `hagrid`'s method
The `hagrid` utility uses a fairly simple brute force process to try to identify the Halpha regions within IPHAS images. Certain assumptions are made and simple algorithms followed. For a description of the method behind `hagrid`, visit the [Approach](https://github.com/rashley2712/hagrid/wiki/Approach-(Algorithm)) page.

# About the utility

The utility package on this GitHub page is called `hagrid` and is a small command-line utility that allows you to load individual CCD images from the IPHAS survey archive, perform some processing on them and then dump the results to disk. It is written in Python 2.7 (it does *not* work in Python 3 yet).  

# Installation

In order to install the utility, just clone the GitHub repository locally. 

    git clone https://github.com/rashley2712/hagrid

The git repository includes a sample input image `r379556-2.fits.fz` and also a sample script `sample.script`. So your first test after installing should be to `cd hagrid` and then run `./hagrid.py sample.script`. The script will proceed to pull out the top 50 Halpha sources and the bottom 50 sky pointings for this CCD image. 

Generally, it is a good idea to ensure that the executable Python script `hagrid.py` is in the $PATH somewhere. What I usually do is create a symbolic link to this file from a directory that is already in the $PATH, for example:

    ln -s /home/[username]/code/hagrid/hagrid.py /home/[username]/bin/hagrid

This means I can start the utility by typing `hagrid` from the shell.

When you run the `hagrid` utility you should get a prompt ready to take the first command: 

    $ hagrid
    Initialising an empty IPHAS data class
    hagrid> 
 

## Dependencies

The IPHAS utility uses several Python libraries. You will need to make sure the following are installed.

* Astropy
* Numpy
* Matplotlib
* Python Image Library (PIL)
* Astroquery

We haven't tested various versions of each library yet, but we can confirm that the following combination works: 
    
    Astropy: 1.3
    Numpy: 1.12.0
    Matplotlib: 1.3.1
    Python Image Library (PIL): 1.1.7
    Astroquery: 0.3.1

Now that the tool is installed, the next thing is to try working through an example with it. You can find a worked example on the [tutorial](https://github.com/rashley2712/hagrid/wiki/Tutorial) page.