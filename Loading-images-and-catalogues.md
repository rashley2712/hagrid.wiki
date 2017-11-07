# IPHAS image processing

## Loading the image
The `generateFileList` utility will create a list of input images that need to be processed for the given WEAVE input pointing. The `hagrid` utility will process each one of these in turn. The first stage is to load the image. The optimal configuration will have an archive of all of the IPHAS images stored locally. This is an archive of nearly 2 terabytes. If this is not available, the `hagrid` tool is able to resort to the IPHAS web site to download the image (via HTTP protocol) although this is probably not recommended for intensive use of the tool. 
    
**Note about caching:** *IPHAS resources that are not stored locally are usually cached by the `hagrid` tool. This includes the IPHAS images as well as star catalogue info that is originally fetched from the Vizier service. Where this cache is stored is configurable in the `hagrid` setup.  By default this is the `/tmp/hagrid` directory.*

Load the image with the command `load [imagename]`. For example:

    load r379556-2.fits.fz

## Plotting the image
Although this is not strictly necessary as part of the algorithm, the next step is to plot the image on the local screen. This is helpful in diagnosing if the algorithm is working well when, later, the resulting catalogue is over plotted on the original image.
Plot the image with the command:

    draw original

<img alt="Displaying the CCD image" src="https://raw.githubusercontent.com/rashley2712/blobs/master/original_Ha.png" width="300px">

## Loading star catalogues
This is an important step to ensure that we exclude the stars and other point sources from our analysis of the H-alpha image. We want to examine only the background. In order to do this we load two star catalogues from the online Vizier service. The first is a known guide star catalogue USNO. This will give us locations and magnitudes of the brightest stars in the field (down to about 12th magnitude). Brighter stars will contribute a physically larger halo to the image which we need to block out. 

The command `load cat [catalogue]` will load a catalogue into `hagrid`. Source catalogues are configurable in the software, but at the moment, two catalogues are available. These are the `dr2` catalogue that contains a list of all of the sources detected by the IPHAS project and described at [IPHAS DR2](http://www.iphas.org/dr2/). The other catalogue is the USNO guide star catalogue containing 526,280,881 sources and described in [Monet et al 1998](http://adsabs.harvard.edu/abs/1998AAS...19312003M). 

Load both catalogues with the following commands.

    get cat dr2
    get cat usno

Now that both catagues are loaded they can be plotted on the image using:

    plot cat dr2
    plot cat usno

<img alt="Displaying the CCD image" src="https://raw.githubusercontent.com/rashley2712/blobs/master/catalogs_plotted.png">

## Masking the stars
The formula we use to mask a star depends on its magnitude. 

    r = 0
    if catalogName=='dr2':
	if CCDseeing!=0:
	   r = 3.0 * 1.5 * CCDseeing
	else:
	    r = 3.0 * 1.5 * object['pixelFWHM'] 
    else:
	if object['mag']>12:
	    r = 40*math.exp((-object['mag']+12)/4)
	elif object['mag']<8:
	    r = 250
	    if object['mag']<7:
		r = 350
	    else: 
	        r = 50
						
	return r
