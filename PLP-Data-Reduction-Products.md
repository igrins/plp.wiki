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
    File that stores many aspects of the 1D spectra in the following extensions.  Columns are x pixel position on the detector and rows are echelle orders.
    * Ext 1 - SPEC_DIVIDE_AOV - Target spectrum divided by its associated A0V standard star and multiplied by a synthetic A0V spectrum of Vega.  This spectrum is roughly telluric corrected and relative flux calibrated.  Good for quicklook purposes or if careful telluric correction and flux calibration is not needed.  If you require a careful telluric correction and flux calibration, we recommend using the data from `.spec.fits` files for the target and associated A0V standard star along with a synthetic spectrum generated from stellar atmosphere models that matches the stellar parameters of the observed standard star.
    * Ext 2 - SPEC_DIVIDE_AOV_VARIANCE - Variance of Ext 1 propagated from the variance in the target and A0V spectra.
    * Ext 3 - WAVELENGTH - The wavelength solution in microns as determined from the OH sky emission lines in the sky frame taken for this night.  Same as `plp/calib/primary/{UTDATE}/SKY_SDC{BAND}_{UTDATE}_{FRAMENO}.wvsol_v1.fits`.
    * Ext 4 - TGT_SPEC - Target spectrum used in Ext 1.  Same as `plp/outdata/{UTDATE}/SDC{BAND}_{UTDATE}_{FRAMENO}.spec.fits`.
    * Ext 5 - TGT_SPEC_VARIANCE - Variance of target spectrum in Ext 4.   Same as `plp/outdata/{UTDATE}/SDC{BAND}_{UTDATE}_{FRAMENO}.variance.fits`.
    * Ext 6 - A0V_SPEC - Standard A0V star spectrum which the target spectrum is divided by in Ext 1.  The A0V spectrum used is set by the frame number given in GROUP2 for a target in the recipe log.  If no star is specified in GROUP2, the PLP will grab the nearest A0V standard spectrum to use.  Same as `plp/outdata/{UTDATE}/SDC{BAND}_{UTDATE}_{FRAMENO}.spec.fits`.
    * Ext 5 - A0V_SPEC_VARIANCE - Variance of standard A0V spectrum in Ext 6.  Same as `plp/outdata/{UTDATE}/SDC{BAND}_{UTDATE}_{FRAMENO}.variance.fits`.

    * Ext 8 - VEGA_SPEC - Synthetic spectrum of Vega of which is multiplied by the target divided by standard A0V star spectrum in Ext 1.  The vegallpr25.50000resam5 model by R. Kurucz [http://kurucz.harvard.edu/stars.html](http://kurucz.harvard.edu/stars.html).
    * Ext 9 - SPEC_DIVIDE_CONT - 
    * Ext 10 - SPEC_DIVIDE_CONT_VARIANCE -
    * Ext 11 - MASK -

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

* `plp/outdata/{UTDATE}/`

  * `flexure_H.csv` and `flexure_K.csv`

  * `telluric_shift_H.csv` and `telluric_shift_K.csv`

  * `a0v.db`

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

* `plp/calib/primary/{UTDATE}/`

  * `distortion.db`

  * `flat_off.db`

  * `flat_on.db`

  * `register.db`

  * `wvsol.db`

* `plp/calib/secondary/{UTDATE}/FLATSDC_{BAND}_{UTDATE}_{FRAMENO}.flat_deriv.fits`


