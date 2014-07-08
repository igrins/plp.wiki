The initial wavelength solution is based on the OH lines.

Excluding weak and unambiguous lines, about ~250 OH lines are detected in H and ~120 in K. However, most of these lines are doublets, so the number of points meaningful for wavelength solution is about half of them.

Given that there are about 20 orders, number of points per order in ~5 for H. For K, OH lines are only detected in higher orders (short wavelengths) and average number of points (for orders with OH lines) is also similar. Thus, it is not very reliable to derive the wavelength solution for each order.

Below, two approach of 2-D fitting the all the available points is described.

The first approach is to do 2-D polynomial fitting, as in the ecidentify in IRAF. In this case, x-direction is x-pixel coordinates of detected lines and y-direction is its order. The z-value is known wavelength of the lines (multiplied by its order number; see ecidentify for detauls).

Here is an example result for H band.

[[ecfit/ecfit_20140316_H_fig1.png]]

4th-order Chebyshev polynomials for x and 3rd-order for y are used. The fit residual is generally better than 0.3 pixel.

However, this is more problematic for K band. Since OH lines are not detected in low order K bands, 

[[ecfit/ecfit_20140316_K_fig1.png]]
