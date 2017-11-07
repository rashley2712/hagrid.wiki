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

Each section below will describe individual points of the above algorithm in more detail.

# Input sources and component images
While the input and output of the process involves WEAVE pointings which cover PI degrees^2 of sky, the algorithm operates on individual IPHAS images which only cover 22x11 arcminutes^2. This means that, for every input WEAVE pointing, there are several hundred images which need to be processed by `hagrid` to return the final pointing catalogue for WEAVE. In order to determine which images are relevant to the WEAVE input, `hagrid` has a built-in utility called `generateFileList` which takes an RA, DEC, radius and returns a list of all of the IPHAS images that are in the DR2 database that have centres within the specified area. This is then passed to the main `hagrid` process which works through each image *independently* in order to produce a set of Halpha and sky pointings per image. Once *all* of the relevant images have been processed, the resulting sets of pointings are merged together to create a master list of pointings for the WEAVE input. 

## Loading images and stellar source catalogues
For each image in the source list for our input region we start with loading the IPHAS Ha image and a couple of corresponding stellar source catalogues. 

This is described in: [loading images and catalogues](https://github.com/rashley2712/hagrid/wiki/Loading-images-and-catalogues).

## Generating the superpixels
Once the original image has been suitably masked, which means masking out all of the stellar sources and the bad pixels (as described above), then we can proceed with generating the superpixels. Note that it is possible to generate superpixels without performing the masking, but this will lead to contamination of stellar sources into the Ha bright regions. 

## Finding the peak within a superpixel
The Ha peak value returned the mean value of a 3x3 pixel region around the (x,y) position of the peak value. Note that masked pixels and pixels off the edge of the superpixel are ignored in this calculation. In other words, a peak that is located at the border of the superpixel will have fewer neighbouring pixels contributing to the mean. And it is possible that the mean value will be the same as the peak value itself. 


