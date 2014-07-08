
Aperture for each order is traced from the master FLAT_ON image.

The y-derivative of the flat image created, and its minima and maxima are traced to from an aperture for each order.

Here is an example of y-derivative images for H & K.

[[aperture/flat_on_y_derivative_20140525_HK.png]]

Tracing the minima & maxima of these image results in following apertures.

[[aperture/aperture_trace_20140525_HK.png]]

In the above example, trace for each order is separately fitted with 4th order Chebyshev polynomial. And then the fit parameters are adjusted so that a good-enough trace is estimated for those order with incomplete y-derivative traces. This results in a systematic error of ~0.5 pixel. An alternative approach of fitting all the traces with 2-d Chebyshev polynomial need to be examined.
