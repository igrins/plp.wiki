# IGRINS PLP Data Reduction Products

Below is a list of all the data products from the IGRINS PLP along with descriptions.

* `plp/outdata/{UTDATE}/SDC{BAND}_{UTDATE}_{FRAMENO}.`

  * `spec.fits` <br>
    Extracted 1D spectra.  Columns are x pixel position on the detector and rows are echelle orders.

  * `variance.fits` <br>
    Variance (1 sigma standard deviation squared) for the extracted 1D spectra.  Columns are x pixel position on the detector and rows are echelle orders.

  * `sn.fits` <br>
    Signal-to-noise **per resolution element (not pixel!)** for the extracted 1D spectra.  We recommended the user use `.variance.fits` for the uncertainty.  Columns are x pixel position on the detector and rows are echelle orders.

  * `spec_a0v.fits` <br>
    File that stores many aspects of the 1D spectra in the following extensions
    * Ext 1 -
    * Ext 2 -
    * Ext 3 -
    * Ext 4 -
    * Ext 5 -
    * Ext 5 -
    * Ext 5 -
    * Ext 5 -

  * `spec_flattened.fits`

  * `spec2d.fits`

  * `var2d.fits`

  * `wvlcor_image.fits`

  * `debug_image.fits`

  * `slit_profile.json`

  * `flat_off.fits`

  * `flat_on.fits`

  * `flat_on.json`

  * `flat_normed.fits`

* `plp/outdata/{UTDATE}/

  * 

* `plp/calib/primary/{UTDATE}/SKY_SDC{BAND}_{UTDATE}_{FRAMENO}.`

  * `wvsol_v1.fits`

  * `wvlsol_v1.json`

  * `wavelength_map.fits`

  * `fixed_pixels.json`

  * `order_map_masked.fits`

  * `slitoffsset_map.fits`

  * `slitpos_map.fits`

  * `volumefit_coeffs.json`


* `plp/calib/primary/{UTDATE}/FLAT_SDC{BAND}_{UTDATE}_{FRAMENO}.`

  * `bias_mask.fits`

  * `flat_off_bg.fits`

  * `hotpix_mask.fits`

  * `centroid_solutions.json`

  * `centroids.json`

  * `deadpix_mask.fits`

  * `flat_bpixed.fits`

  * `flat_mask.fits`

* `plp/calib/primary/{UTDATE}/ORDERFLAT_SDC{BAND}_{UTDATE}_{FRAMENO}.`

  * `.fits`

  * `.json`


* `plp/calib/primary/{UTDATE}/SDC{BAND}_{UTDATE}_{FRAMENO}.`

  * `sky_flexcorr.fits`

  * `aligning_matrix.json`

  * `identified_lines.json`

  * `aligning_matrix.json`

  * `multi_spec.fits`

  * `oned_spec.json`

  * `orders.json`

  * `wvlsol_v0.json`

* `plp/calib/primary/{UTDATE}/

  * `distortion.db`

  * `flat_off.db`

  * `flat_on.db`

  * `register.db`

  * `wvsol.db`



