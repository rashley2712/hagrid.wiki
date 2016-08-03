#Welcome to the *HAGRID* wiki!

Here you will find instructions on how to install and use the `hagrid` image processing utility that was designed to find Ha nebulosities for use in determining pointing for the WEAVE, the new wide-field fibre-fed spectroscopy facility for the prime focus of the 4.2m William Herschel Telescope.

You can find the most recent presentation discussing the aims and the status of the project by visiting [WEAVE-IPHAS project status](http://tinyurl.com/weaveiphas). 

#About the utility

The utility package on this GitHub page is a small command-line utility that allows you to load individual CCD images from the IPHAS survey archive, perform some processing on them and then dump the results to disk. It is written in Python 2.7 (it does *not* work in Python 3 yet).  

#Installation

In order to install the utility, just clone the GitHub repository locally. 

    git clone https://github.com/rashley2712/hagrid

You will also need to ensure that the executable Python script `processIPHAS.py` is in the $PATH somewhere. What I usually do is create a symbolic link to this file from a directory that is already in the $PATH, for example:

    ln -s /home/[username]/code/hagrid/processIPHAS.py /home/[username]/bin/hagrid

This means I can start the utility by typing `hagrid` from the shell.

When you run the IPHAS utility you should get a prompt ready to take the first command: 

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
    
    Astropy: 1.1.dev12206
    Numpy: 1.9.1
    Matplotlib: 1.3.1
    Python Image Library (PIL): 1.1.7
    Astroquery: 0.3.1    

Now that the tool is installed, the next thing is to try working through an example with it. You can find a worked example on the [Sample](https://github.com/rashley2712/IPHAS/wiki/Sample-run) page.