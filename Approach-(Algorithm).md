This page explains the method that `hagrid` uses to identify the Halpha nebulosities in the IPHAS images. The process involves several key steps. 

The expected input to `hagrid` is a simple a 'region of the sky'. For the purpose of this project, the input is going to be a WEAVE pointing. This is a pointing defined for the new WEAVE camera that is currently being commissioned for the William Herschel Telescope at the ING in La Palma. A WEAVE pointing is simply defined by and RA and DEC with a field of view that has a radius of 1 degree. In other words, a cone covering PI degrees^2 of sky. Within that cone, `hagrid` is expected to return several hundred pointings that coincide with regions of Halpha luminosity that are bright spots or 'knots'. In addition, the process is also expected to return a list of pointings that coincide with low overall luminosity that can be considered 'sky' reference pointings. 

* Input (RA, DEC, 1 degree radius)
* Output (RA, DEC of Halpha bright regions) X 700  
* Output (RA, DEC of low luminosity (sky) region) x 50

At a high level, the approach can be defined as follows:

1. Determine which component IPHAS images contribute to the area defined in the input WEAVE pointing. Typically this is about 200-300 images (per wavelength band) for a 1 degree region of sky. 
1. Load each image, and for each image in turn...
    1. Load DR2 catalogue of point sources for this image.
    1. Load a bright star point source catalogue for this image. 
    1. Use these two catalogues to create a star mask for this image, effectively masking out all star sources from the image, leaving on the diffuse background. 
    1. Apply the mask to the image, removing the stars. 
    1. Divide the image up into superpixels (typically 25x25 pixels).
    1. In each superpixel, compute the mean pixel ADU count, the peak ADU count and the variance per pixel. Making sure that masked pixels are excluded from this calculation. 
    1. Rank all of the superpixels in order of decreasing mean pixel value.
    1. Starting the the first superpixel, choose the next 50, making sure that each one chosen is at least a few arcminutes away from every other choice in the list.  
    1. Save this list of top 50 pointings.
    1. Now move up the list from the bottom (the lowest mean value superpixels). 
    1. Choose 7 of these ensuring that they are all separated by a minimum of several arcminutes. 
    1. Store these a 'sky pointings' 
1. Once all of the images are process like this, run through all of the saved catalogues and merge them into one, trimming excess sources. 
1. There is now one merged catalogue for H-alpha pointings and another for 'sky' pointings. These can be used as input to the WEAVE fibre optimisation procedure. 

# Component images
While the input and output of the process involves WEAVE pointings which cover PI degrees^2 of sky, the algorithm operates on individual IPHAS images which only cover 22x11 arcminutes^2. This means that, for every input WEAVE pointing, there are several hundred images which need to be processed by `hagrid` to return the final pointing catalogue for WEAVE. In order to determine which images are relevant to the WEAVE input, `hagrid` has a built-in utility called `generateFileList` which takes an RA, DEC, radius and returns a list of all of the IPHAS images that are in the DR2 database that have centres within the specified area. This is then passed to the main `hagrid` process which works through each image *independently* in order to produce a set of Halpha and sky pointings per image. Once *all* of the relevant images have been processed, the resulting sets of pointings are merged together to create a master list of pointings for the WEAVE input. 

# IPHAS image processing

## Loading the image
The `generateFileList` utility will create a list of input images that need to be processed for the given WEAVE input pointing. The `hagrid` utility will process each one of these in turn. The first stage is to load the image. The optimal configuration will have an archive of all of the IPHAS images stored locally. This is an archive of nearly 2 terabytes. If this is not available, the `hagrid` tool is able to resort to the IPHAS web site to download the image (via HTTP protocol) although this is probably not recommended for intensive use of the tool. 
    
**Note about caching:** *IPHAS resources that are not stored locally are usually cached by the `hagrid` tool. This includes the IPHAS images as well as star catalogue info that is originally fetched from the Vizier service. Where this cache is stored is configurable in the `hagrid` setup.  By default this is the `/tmp/hagrid` directory.*

## Plotting the image
Although this is not strictly necessary as part of the algorithm, the next step is to plot the image on the local screen. This is helpful in diagnosing if the algorithm is working well when, later, the resulting catalogue is over plotted on the original image. ![Displaying the CCD image](https://raw.githubusercontent.com/rashley2712/blobs/master/original_Ha.png)

## Loading star catalogues
This is an important step to ensure that we exclude the stars and other point sources from our analysis of the H-alpha image. We want to examine only the background. In order to do this we load two star catalogues from the online Vizier service. The first is a known guide star catalogue USNO. This will give us locations and magnitudes of the brightest stars in the field (down to about 12th magnitude). Brighter stars will contribute a physically larger halo to the image which we need to block out. 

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

## Generating the superpixels
Once the original image has been suitably masked, which means masking out all of the stellar sources and the bad pixels (as described above), then we can proceed with generating the superpixels. Note that it is possible to generate superpixels without performing the masking, but this will lead to contamination of stellar sources into the Ha bright regions. 

## Finding the peak within a superpixel
The Ha peak value returned the mean value of a 3x3 pixel region around the (x,y) position of the peak value. Note that masked pixels and pixels off the edge of the superpixel are ignored in this calculation. In other words, a peak that is located at the border of the superpixel will have fewer neighbouring pixels contributing to the mean. And it is possible that the mean value will be the same as the peak value itself. 

