This page explains the method that `hagrid` uses to identify the Halpha nebulosities in the IPHAS images. The process involves several key steps. 

The expected input to `hagrid` is a simple a 'region of the sky'. For the purpose of this project, the input is going to be a WEAVE pointing. This is a pointing defined for the new WEAVE camera that is currently being commissioned for the William Herschel Telescope at the ING in La Palma. A WEAVE pointing is simply defined by and RA and DEC with a field of view that has a radius of 1 degree. In other words, a cone covering PI degrees^2 of sky. Within that cone, `hagrid` is expected to return several hundred pointings that coincide with regions of Halpha luminosity that are bright spots or 'knots'. In addition, the process is also expected to return a list of pointings that coincide with low overall luminosity that can be considered 'sky' reference pointings. 

* Input (RA, DEC, 1 degree radius)
* Output (RA, DEC of Halpha bright regions) X 700  
* Output (RA, DEC of low luminosity (sky) region) x 50

# Component images
While the input and output of the process involves WEAVE pointings which cover PI degrees^2 of sky, the algorithm operates on individual IPHAS images which only cover 22x11 arcminutes^2. This means that, for every input WEAVE pointing, there are several hundred images which need to be processed by `hagrid` to return the final pointing catalogue for WEAVE. In order to determine which images are relevant to the WEAVE input, `hagrid` has a built-in utility called `generateFileList` which takes an RA, DEC, radius and returns a list of all of the IPHAS images that are in the DR2 database that have centres within the specified area. This is then passed to the main `hagrid` process which works through each image *independently* 
