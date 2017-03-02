For extraction from a stellar spectrum taken in ABBA mode, we utilize a slightly modified version of the optimal extraction of Horne (1986).

The 1d spectra are extracted from a flat-fielded, bad-pixel-masked A-B image.

The spatial profile is derived from the A-B image, and the profile has both plus and minus part. The 1-d spectra is basically weighted mean of (A-B) divided by the normalized profile, thus it all becomes plus in the end.
The variance map is basically derived using the A+B with additional variance term added. We assume ideal case where there is no sky remained in the A-B image (this may not true and need to be improved), and sky is assumed to be zero in the extraction.

When extraction is performed, each pixel is shifted back to match the reference position according to the distortion map, and registered to its reference pixel. The weighted mean is calculated according to their reference pixel. The registering is simply done in nearest-neighbor kind of way which need to be improved in the future.

The extracted spectra is stored as a 2-d image where the x-axis is pixel position and y-axis is order. The wavelength solution for each order is stored in the header as a Chebyshev polynomial. The file is meant to be compatible with IRAF products and should work with IRAF splot and other tools.



