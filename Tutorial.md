This page describes an example run through of the IPHAS utility, highlighting some of the features that are currently available. This example will be updated as the feature list is extended.

1. Make sure you have the IPHAS utility in your $PATH. This means having `hagrid.py` in your path. The way I do this is to make a symbolic link called `hagrid`, located in a directory already in my path that points to wherever the `hagrid.py` script is located. 

2. Bundled in to the git repository is a sample IPHAS Halpha image, r379556-2.fits.fz. The image was chosen as it contains a nice example of an Halpha-rich region to experiment with. If you have your own source of IPHAS images, you can use one of those too. 

3. Load the IPHAS utility by running `hagrid.py` or if you have aliased it `hagrid`.

        $ hagrid
        Initialising an empty IPHAS data class
        hagrid> 

4. You can check the versions of Python and the various libraries you have installed locally by typing `versions`. Note: For all commands in this utility, you can type a shorter version of the command provided that it is non-ambiguous. So, for example, typing `ver` will also work. 

5. You can see a list of currently available commands by typing `help`.  More detailed help can be found by typing `help [command]`. Note that the help text is still in its infancy, but it will be updated soon. 

6. Let's load an IPHAS CCD image. `load r379556-2.fits.fz`. The CCD will load and you will see some information about the image including world coordinates, transformations, etc. This will be cleaned up a bit in subsequent versions. 

7. You can view all of the FITS headers by typing `show headers`. In individual header can be found by typing `show [header]`. For example, `show WFFBAND` will tell you the filter used for the image. 

8. To see the image, use the command `draw original`. The CCD will now be displayed in a Matplotlib window. The default size for this window is 8in high (images are display in portrait mode). You can adjust the plot window size by using the `set plotwindowsize [x]` which will set the plot window size to [x] inches in height. 

    <p align="center"><img src="https://raw.githubusercontent.com/rashley2712/blobs/master/iphas_original.png" alt="Matplotlib window showing CCD image." width="300"></p>

9. Now let's load a catalogue containing sources of bright stars. The `hagrid` code is written such that it is possible to easily add new catalogue sources by specifying some basic parameters. At the moment, this functionality is not exposed in a configuration file, but it will be in a future version. To load the catalogue we need to specify the catalogue name. You can see a list of (potentially) available catalogues (at Vizier) by typing `cats`. Give the `cats` command a few seconds to run.... it is making an online query to the Vizier web service. Also note that we need to have a position on the sky before issuing this command. This position will be chosen as the center of the CCD image you have already loaded. Therefore, if you issue this command before an image is loaded, the command will fail. 

    `get cat usno` 

The USNO-2 catalogue will now be loaded. The utility first looks for a cached version of this catalogue (for this CCD), using the filename `r[run-number]-[CCD-number]_[cat]_cache.fits` for example, `r543993-1_usno_cache.fits`. If it cannot find it, it then goes to Vizier to fetch the results, using the Astroquery library. The default directory for the cached catalogs is `/tmp/hagrid_cache` but this can be changed using the `set cachedir [path]` command.

> The get cat command will then try to save a cached version of the catalogue to the cache directory. The default directory for a cache file is in your local `/tmp` directory, in a sub-directory called `/tmp/hagrid`. 

The tool then automatically strips out any sources returned that fall outside of the boundaries of the CCD image. This should not be necessary if Astroquery returns only the sources as specified in the RA, DEC boundaries sent to it. I suspect there is a small bug here, most likely in this tool. This needs to be investigated.  

10. To list all of the objects in the catalogue, use `type cat [catalog name]`. For example `type cat usno`.

11. Plot the catalog on the CCD image preview, `plot cat usno`.

    <p align="center"><img src="https://raw.githubusercontent.com/rashley2712/blobs/master/iphas_usno.png" alt="Matplotlib window showing CCD image with USNO catalogue plotted." width="300"></p>

12. Before loading the DR2 catalogue, we need to make sure that we are going to query Vizier to a deep enough magnitude. Let's set the magnitude limit. `set maglimit 22`. 

13. Now get the `DR2` catalogue as well. `get cat dr2`. Plot this catalogue on the image, `plot cat dr2`.

14. The next step is to create an image mask to apply to the original image that will mask out all of the stars (or point sources). First build a mask of all of the USNO sources, `mask usno`. 

    <p align="center"><img src="https://raw.githubusercontent.com/rashley2712/blobs/master/iphas_usno_mask.png" alt="Matplotlib window showing CCD image with USNO catalogue plotted." width="300"></p>

15. Also create a mask for the DR2 sources, `mask dr2`. 

16. It is a good idea to mask out the border areas of the CCD. At the moment the default width is 50 pixels, but this will be configurable soon. `mask border`

    <p align="center"><img src="https://raw.githubusercontent.com/rashley2712/blobs/master/iphas_border.png" alt="Matplotlib window showing CCD image with USNO catalogue plotted." width="300"></p>

17. We can now apply the mask to our original image. `apply`

    <p align="center"><img src="https://raw.githubusercontent.com/rashley2712/blobs/master/iphas_masked_zoom.png" alt="Zoom in on the masked image." width="300"></p>

18. We can define the superpixel size using `set superpixelsize [n]`. For example, let's try 25x25, `set superpixelsize 25`. 

19. Now make the superpixels. `make pixels`. 

    <p align="center"><img src="https://raw.githubusercontent.com/rashley2712/blobs/master/iphas_superpixels.png" alt="Superpixels shown as a grid.." width="300"></p>

20. Now we can fetch the top pointings and place them in a stored object. For this we use the command, `get pointings [n] [stored_object]`, where `[n]` is the number of pointings we want. For top pointings make `n` a positive number and for bottom pointings a negative number. `[stored_object]` is the name of the object that we want to store the pointings in for later use. 

    So, to get the top 50 pointings and put them in an object called "top_pointings" we use the command, `get pointings 50 top_pointings`.

    ... and to get the 30 bottom pointings we use, `get pointings -30 bottom_pointings`.

    If we want to set the minimum distance between pointings we can set this using `set spacinglimit [arcminutes]`.

21. Now we can plot those top pointing. `plot object top_pointings`. 

    <p align="center"><img src="https://raw.githubusercontent.com/rashley2712/blobs/master/iphas_toppointings.png" alt="Top pointing for this CCD." width="300"></p>

22. Now that we have the pointings for this CCD we can dump these to disk. We will use the `dump` command for this. 

23. In order to dump the current image to disk as a PNG file, type the command `dump image [filename].png`.

24. To dump a pointing list to disk, you can type `dump [object_name] [filename] [format]`. So, for example, to dump the top_pointings to disk as a FITS file, type `dump top_pointings top_sources.fits fits`. 

25. All of the above can be scripted. See the Wiki page on [scripting the IPHAS tool](https://github.com/rashley2712/hagrid/wiki/Scripting).


