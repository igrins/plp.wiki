The IGRINS pipeline version 2.2 depends on following packages. The version number of these modules in the development environment is shown in the parentheses. The pipeline may not work with older version of these modules. I personally recommend you to use conda package management system (https://conda.io). Although it is not essential, it is recommended that you create a separate environment.

- numpy (1.8.2) *1.8.1
- scipy (0.14.0)
- astropy (0.3.2)
- stsci.image (2.1)
- matplotlib (1.4.0) *1.3.1
- pandas (0.14.1, optional. required for html output of plot-spec recipe) *1.13.1
- jinja2 (2.7.2, optional. required for html output of plot-spec recipe)

``` sh
> conda create -n igr-pipe python=2.7 # create an environment named "igr-pipe" (use whatever name you like)
> source activate igr-pipe # activate the environment
> conda install numpy=1.8.2 scipy=0.14.0 astropy=0.3.2 matplotlib=1.4.0 pandas=0.14.1 jinja2=2.7.2
> conda install -c http://ssb.stsci.edu/astroconda stsci.image=2.1
```

Of course you can install packages like jupyter notebook if you want.

``` sh
> conda install jupyter
```
 
Once you have your dependency sorted out, you have to download the current version of pipeline. You may download the most recent tarball of the pipeline package from [this page](https://github.com/igrins/plp/releases).
If you are not familiar with "git", you can use "git clone" to download the source.

```sh
> git clone https://github.com/igrins/plp.git
```

No separate installation process is required for now, and you are supposed run everything within the source directory (this may change eventually). In the source directory, you should see a file called "igr_pipe.py", which is the main executable to run the pipeline. Try to run it like below, and you should see a similar error message.

```sh
> python ./igr_pipe.py 
usage: igr_pipe.py [-h]
                   {flat,thar,sky-wvlsol,a0v-ab,stellar-ab,extended-ab,extended-onoff,plot-spec,publish-html}
                   ...
igr_pipe.py: error: too few arguments
```

The first step you have to do is to make a link to IGRINS rawdata. The "indata" directory should contain or point to the directory where the rawdata is organized by its UT date. For example, "indata/20140525" should contain data taken in 2014-05-25.

```sh
> ls indata/20140525
IGRINS_DT_Log_20140525-1_H.txt  SDCH_20140525_0083.fits
IGRINS_DT_Log_20140525-1_K.txt   SDCK_20140525_0001.fits
IGRINS_DT_Log_20140526-1_H.txt   SDCK_20140525_0002.fits
IGRINS_DT_Log_20140526-1_K.txt   SDCK_20140525_0003.fits
SDCH_20140525_0001.fits          SDCK_20140525_0004.fits
SDCH_20140525_0002.fits          SDCK_20140525_0005.fits
SDCH_20140525_0003.fits          SDCK_20140525_0006.fits
...
```

To run the pipeline, you need to have a log file listing observation groups and recipe names to be applied. While we provide recipe logs for 2014-05 and 2014-07 runs (files are under directory called "recipe_logs"), you need to create the log file for your own run unfortunately. This is necessary as no recipe information is recorded in the fits header or other logs during the observations. See [[this link|How to prepare recipe logs]] for instruction to prepare the recipe log file. Here we assume that you already have the recipe log.

```sh
> ls recipe_logs
20140524.recipes  20140707.recipes  20140710.recipes  20140713.recipes
20140525.recipes  20140708.recipes  20140711.recipes
20140526.recipes  20140709.recipes  20140712.recipes
```

The order of pipeline processing is

1. flat
2. register-sky (use sky frame to do bootstrapping and an initial wavelength solution)
3. wvlsol-sky (Sky lines for full wavelength solution)
4. a0v-ab (extract spectra for A0V telluric standard stars)
5. stellar-ab, extended-ab, extended-onoff

For example, to process flat for a day of 20140525,

```sh
> python ./igr_pipe.py flat 20140525 -s 64 -b "H" 
```

This will process "H" band data of a group whose first ObsID is 64 using recipe "FLAT".

There may be multiple observation groups with recipe name of "FLAT", and the default behavior is to process all the groups and both "H" and "k" band. For this, you can simply do

```sh
> python ./igr_pipe.py flat 20140525
```

The processed data will be saved under "calib/primary/20140525" and "outdata/20140525". "calib/primary" will contain files required by other recipes. Under the directory "outdata/20140525/qa", several figures should have been generated. It is supposed to help you with the quality assurance, although it is not as complete and descriptive as it meant to be. =

Next is to do "register"

```sh
> python ./igr_pipe.py register-sky 20140525 -b "H"
```

As before, this will only process "H" band data. Remove '-b "H"' to process both "H" and "K" bands data.

Next is Sky.

```sh
> python ./igr_pipe.py wvlsol-sky 20140525 -b "H"
```

Now, we have all the calibration files ready to extract spectra.

```sh
> python ./igr_pipe.py a0v-ab 20140525 -b "H" -s 16
```

This will extract H band spectra of A0V star from a group whose first ObsID is 16 (24 Oph). To extract H- and K- spectra of all A0V stars,

```sh
> python ./igr_pipe.py a0v-ab 20140525
```

It is time to extract spectra of target objects.

```sh
> python ./igr_pipe.py stellar-ab 20140525 -b "H" -s 11
```

This will extract H-band spectra of a group with starting obsID of 11 (V2247Oph). Again, to extract all target spectra (with recipe name STELLAR_AB).

```sh
> python ./igr_pipe.py stellar-ab 20140525
```

[[Here|One dimensional spectra extraction]] is some more details on the extraction with available options.

The extracted spectra will be saved under "outdata/20140525" with file name ending with "spec.fits". The file should be compatible with tools like IRAF splot. To quick-look view of the spectrum, 

```sh
> python ./igr_pipe.py plot-spec 20140525 -b "H" -s 11 -i -m
```

This will give two matplotlib figures. The first figure shows extracted spectra and its S/N. The second figure (lower panel) is target spectra divided by A0V spectra for quick telluric correction. The upper panel is the spectra of (flattened) A0V spectra for comparison. Note that this is for quick-look only.
Without "-i" option, a static figure is saved under the "qa" directory. Supplying "--html-output" option will produce files related to html output under "html/20140525". With "-m" option, a model spectra of Vega is multiplied to the divided spectra.

Similar to "stellar-ab", you can process "extended-ab" and "extended-onoff". The extraction of 1d spectra from extended source is not optimal and needs to be improved. "extended-ab" is for compact extended source which was observed in ABBA mode. "extended-onoff" is for extended source with large extent where a separate off position was observed. 


```sh
> python ./igr_pipe.py extended-ab 20140525
```

```sh
> python ./igr_pipe.py extended-onoff 20140525
```

Here ia a small script that go through all the necessary recipes.

```sh
UTDATE=20140525
for RECIPE in flat register-sky wvlosl-sky a0v-ab stellar-ab extended-ab extended-onoff
do
 python igr_pipe.py $RECIPE $UTDATE
 rc=$?
 if [ $rc != "0" ]; then
   exit $rc
 fi
done
```

To produce interactive html page,

```sh
UTDATE=20140525
python igr_pipe.py plot-spec $UTDATE --html-output
python igr_pipe.py publish-html $UTDATE
```


In this case, the last recipe "publish-html" produces the extracted spectra under "html/20140525" as html pages.

To check the spectra, you may need to run a web server under the "html" directory. The easiest way is to use python's SimpleHTTPServer module.

```sh
cd html
python -m SimpleHTTPServer
```

This will run a very simple web server listening to port 8000. Now in your browser, visit "http://localhost:8000/20140525/".

You will see a list of targets observed in 20140525. The links on the right side will give you extracted spectra.

If you have a firefox, you don't need to run a webserver.

```sh
> firefox html/20140525/index.html
```

You may be able to do this with other browser. It depends on the security policy of your browser (with chrome, running this way would not give you correctly rendered page because of the default security policy of chrome.)

## When some calibration observation is missing.

The current pipeline requires FLAT, THAR, SKY calibrations for each night. Often, some of these calibration files are missing.
The easiest workaround is to make a symlink to existing calibration directory. For example, no calibration files are available for 20140712. You may use calibrations from 20140710. What you have to do link "calib/primary/20140710" to "calib/primary/20140712".

```sh
> cd calib/primary
> ln -s 20140710 20140712
```

You can now be able to extract spectra of 20140712 using recipes like "A0V_AB", "STELLAR_AB", etc.

