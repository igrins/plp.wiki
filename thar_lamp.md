## ThAr lamp as calibrator

Currently, there a a few issues that prevent ThAr lamp as a main wavelength calibrator.

First of all, the number of identifiable lines are relatively small.

While the observed spectra of the lamp show large number of lines, only the bright ones are coincident with the published line list.

Here is an example spectrum of H band order #119.

[[thar/ThAr_H_o119.png]]
[show full size](thar/ThAr_H_o119.png)

* The black solid line is the IGRINS observed spectrum. Blue and yellow lines are from adjacent orders.
* Black vertical lines in the negative value range is the line list from the literatures.

The wavelength solution derived using the OH lines are applied and it should be good to ~0.3 pixel in the H band. While bright lines are well matched to the literature ones, many observed lines are not identifiable and may lines in the literature is not shown in the IGRINS ThAr spectra.

Around 80 lines are identified in the H band. The number of lines in the K band is around 60.

Identifying lines from K band ThAr need to be more careful. Below is the typical image of ThAr lamp. Note the vertical artifact around bright lines. Thus artifact of bright lines in the adjacent order would be picked up as lines.

[[thar/ThAr_K_streak.png]]

Here is the extracted spectra of K band order 85. The contribution of bright lines in adjacent orders are estimated and they are plotted as gray filled area (the method currently used is not perfect although should be suitable for line identification purpose. This may need to improved if required). For example, two lines around 2.086 um are not real lines but artifacts. We can see that there are several other lines that are not real. The wavelength solution is again from OH lines. And, given the lack of OH lines in the lower orders, the applied wavelength solution may not be reliable. However, it seems that solution is still reasonable good in these orders.

[[thar/ThAr_K_o085.png]]
[show full size](thar/ThAr_K_o085.png)

## IGRINS spectra of ThAr lamp

Visit the links below to take a look at the observed ThAr spectra.

* **[IGRINS ThAr H-band spectra](http://leejjoon.kasi.re.kr/igrins/ThAr/H.html)**
* **[IGRINS ThAr K-band spectra](http://leejjoon.kasi.re.kr/igrins/ThAr/K.html)**


## Prospects

* Given that 60~80 lines are identifiable in H & K, ThAr alone may not be used for reliable wavelength solutions. 
* However, ThAr lamp still may be useful when combined with other calibrator such as sky OH lines. 
* We note that, unlike OH lines, several lines are identified in the lower orders of K.

An example approach is to observe the ThAr lamp at the beginning of the observation run, and then derive the initial wavelength solution with relatively small number of fitting free parameters (for example, fixing the coefficient of higher terms at the previous ones).

## Ur-Ne lamp

Identification of the Ur-Neon lamp spectra seems hardly possible.

IGRINS Ur-Ne spectra is compared to the published spectra of Ur-Ne (only part of H-band is available), but the two spectra are quite different. Furthermore, IGRINS Ur-Ne show little coincidence with published linelist of Ur-Ar lamp. 

In the figure below, IGRINS spectra of Ur-Ne lamp (H-band order 119) is shown as positive lines. Ur-Ne spectra from literature is plotted is negative red line and Ur-Ar line lists are shown as vertical lines with negative values.

[[ur_ne/UrNe_H_order119.png]]

The reason for this discrepancy is currently not known.

* **[IGRINS Ue-Ne vs published Ur-Ne](http://leejjoon.kasi.re.kr/igrins/ThAr/ur_H_urne.html)** 
* **[IGRINS Ue-Ne vs Ur-Ar linelist](http://leejjoon.kasi.re.kr/igrins/ThAr/ur_H.html)** 
