# Download the raw data from the Gemini Archive

All the IGRINS-2 raw data is stored in the Gemini Archive (https://archive.gemini.edu).  If you have not done so, create an account and make sure it is tied to your Program ID(s).  

Set the following:
* Program ID or Date.  Note you can input a range of dates.
* Instrument: IGRINS-2
* Processing: Raw Data

![geminiarchive1](https://github.com/user-attachments/assets/0530693c-f9d4-44ad-b6c3-57061a01cc6d)


We recommend searching by each date for your program individually since calibrations are per night and nights are reduced by the Pipeline separately.  Under Date, set UTC to Night and search for and download each night separately.

You will see a list of many exposures appear.  
There are two calibrations you need to download: the blank sky and the flats.
The blank sky has the Object column set to "Blank Sky."  There should only be one blank sky.
The flats have the Class column ast "FLAT" and Type column as "GCALflat."  There should be 30 flat exposures.
You science targets should be labeled "science" in the Class column.  The associated standard stars will be labeled "partnerCal" under Class.

If you see all your targets, standards, a blank sky exposures, and 30 flat exposures you can scroll all the way to the bottom and click the button that says "Download all XYZ files totaling X.YZ GB."  You can also select the checkboxes of only the exposures you want to download and click the button that says "Download Marked Files."

![geminiarchive2](https://github.com/user-attachments/assets/e3baf575-ce3e-4220-92b1-218b00729636)


Repeat the above for every night you have data for your program that you want to reduce.

You can download the data wherever you want.  An example might be to create a directory called `data_from_archive` in your main Pipeline directory and download the tarball for each night there.  Unzip and untar the file after the download is complete.

# Unbundle MEF

The raw data is downloaded is in the MEF format with a filename like `N20240429S0204.fits` and needs to be converted into a format the Pipeline can use.  You will use the `mef_extract.py` script.

Open a terminal and go to your main Pipeline directory

```
> cd directory/to/pipeline
> ls 
Check Order to Order flux calibration.ipynb	indata						pyproject.toml
README.md					jinja_templates					recipe.config
README_IGRINS2.md				make_dtlog.py					recipe_logs
calib						master_calib					recipes
data_from_archive				mef_extract.py					run.sh
html						notebooks					run_no_flexure_correction.sh
igr_pipe.py					outdata						tests
igrins						plp.wiki					utils
```

See what the mef_extract.py script does
```
> python mef_extract.py
usage: mef_extract.py [-h] [--mefdir MEFDIR] [--outdir OUTDIR] [--disable-match-flats] ut_date

Given the ut_date, read the MEFs files of that date ('N{ut_date}*.fits') and extract H & K spectra extensions into directory of ./indata/{ut_date} with names like
N{ut_date}*_H.fits, N{ut_date}*_K.fits.

positional arguments:
  ut_date               UT Date of Data

options:
  -h, --help            show this help message and exit
  --mefdir MEFDIR       Directory containing MEF files.
  --outdir OUTDIR       Ouput data directory. Default is ./indata/{ut_date}
  --disable-match-flats
                        Disable matching obsnums for seperately taken H and K band flat ON calibrations.

examples: mef_extract.py 20240425
```

The Pipeline reads in the converted raw data from the `indata` directory.  Make directories for each night in `indata`.
```
> mkdir indata/20240425
```

Run the `mef_extract.py` script for each night. This will take a few minutes to run.
```
> python mef_extract.py --mefdir data_from_archive/20240425 --outdir indata/20240425
```
Normally the script will properly account for the flats taken each night.  There should be 30 flat exposures" 10 flat offs, 10 flat ons for the H-band, and 10 flat ons for the K-band.  If the wrong number of flats were taken, you might see a message that says:
```

