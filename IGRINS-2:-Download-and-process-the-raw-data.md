# Download the raw data from the Gemini Archive

All the IGRINS-2 raw data is stored in the Gemini Archive (https://archive.gemini.edu).  If you have not done so, create an account and make sure it is tied to your Program ID(s).  

Set the following:
* Program ID or Date.  Note you can input a range of dates.  We recommend searching by each date for your program individually since calibrations are per night and nights are reduced by the Pipeline separately.  Next to Date, make sure it is set to UTC.
* Instrument: IGRINS-2
* Processing: Raw Data

<img width="1788" alt="geminiarchiveexample" src="https://github.com/user-attachments/assets/7840b015-b36a-4dbc-9e0c-8d7d6ddfe54c" />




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

The raw data is downloaded from the Gemini Archive in the MEF format with a filename like `N20240429S0204.fits`.  The MEF format combines both the H- and K-band exposures for a given obsnumber.  These exposures need to be separated and to be converted into a format the Pipeline can use.  You will use the `mef_extract.py` script to do this.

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
See what the data for a night looks after it has been downlaoded from the archive.
```
> ls data_from_archive/20250109
N20250109S0053.fits.bz2	N20250109S0082.fits.bz2	N20250109S0147.fits.bz2	N20250109S0175.fits.bz2	N20250109S0203.fits.bz2	N20250109S0231.fits.bz2	N20250109S0259.fits.bz2
N20250109S0055.fits.bz2	N20250109S0083.fits.bz2	N20250109S0148.fits.bz2	N20250109S0176.fits.bz2	N20250109S0204.fits.bz2	N20250109S0232.fits.bz2	N20250109S0260.fits.bz2
N20250109S0056.fits.bz2	N20250109S0084.fits.bz2	N20250109S0149.fits.bz2	N20250109S0177.fits.bz2	N20250109S0205.fits.bz2	N20250109S0233.fits.bz2	N20250109S0261.fits.bz2
N20250109S0057.fits.bz2	N20250109S0085.fits	N20250109S0150.fits.bz2	N20250109S0178.fits.bz2	N20250109S0206.fits.bz2	N20250109S0234.fits.bz2	N20250109S0262.fits.bz2
N20250109S0058.fits.bz2	N20250109S0085.fits.bz2	N20250109S0151.fits.bz2	N20250109S0179.fits.bz2	N20250109S0207.fits.bz2	N20250109S0235.fits.bz2	N20250109S0263.fits.bz2
N20250109S0059.fits.bz2	N20250109S0086.fits.bz2	N20250109S0152.fits.bz2	N20250109S0180.fits.bz2	N20250109S0208.fits.bz2	N20250109S0236.fits.bz2	N20250109S0264.fits.bz2
N20250109S0060.fits.bz2	N20250109S0087.fits.bz2	N20250109S0153.fits.bz2	N20250109S0181.fits.bz2	N20250109S0209.fits.bz2	N20250109S0237.fits.bz2	N20250109S0265.fits.bz2
N20250109S0061.fits.bz2	N20250109S0088.fits.bz2	N20250109S0154.fits.bz2	N20250109S0182.fits.bz2	N20250109S0210.fits.bz2	N20250109S0238.fits.bz2	N20250109S0266.fits.bz2
N20250109S0062.fits.bz2	N20250109S0089.fits.bz2	N20250109S0155.fits.bz2	N20250109S0183.fits.bz2	N20250109S0211.fits.bz2	N20250109S0239.fits.bz2	N20250109S0267.fits.bz2
N20250109S0063.fits.bz2	N20250109S0090.fits.bz2	N20250109S0156.fits.bz2	N20250109S0184.fits.bz2	N20250109S0212.fits.bz2	N20250109S0240.fits.bz2	N20250109S0268.fits.bz2
N20250109S0064.fits.bz2	N20250109S0091.fits.bz2	N20250109S0157.fits.bz2	N20250109S0185.fits.bz2	N20250109S0213.fits.bz2	N20250109S0241.fits.bz2	N20250109S0269.fits.bz2
N20250109S0065.fits.bz2	N20250109S0092.fits.bz2	N20250109S0158.fits.bz2	N20250109S0186.fits.bz2	N20250109S0214.fits.bz2	N20250109S0242.fits.bz2	N20250109S0270.fits.bz2
N20250109S0066.fits.bz2	N20250109S0093.fits.bz2	N20250109S0159.fits.bz2	N20250109S0187.fits.bz2	N20250109S0215.fits.bz2	N20250109S0243.fits.bz2	N20250109S0271.fits.bz2
N20250109S0067.fits.bz2	N20250109S0094.fits.bz2	N20250109S0160.fits.bz2	N20250109S0188.fits.bz2	N20250109S0216.fits.bz2	N20250109S0244.fits.bz2	N20250109S0272.fits.bz2
N20250109S0068.fits.bz2	N20250109S0097.fits.bz2	N20250109S0161.fits.bz2	N20250109S0189.fits.bz2	N20250109S0217.fits.bz2	N20250109S0245.fits.bz2	N20250109S0273.fits.bz2
N20250109S0069.fits.bz2	N20250109S0098.fits.bz2	N20250109S0162.fits.bz2	N20250109S0190.fits.bz2	N20250109S0218.fits.bz2	N20250109S0246.fits.bz2	N20250109S0274.fits.bz2
N20250109S0070.fits.bz2	N20250109S0135.fits.bz2	N20250109S0163.fits.bz2	N20250109S0191.fits.bz2	N20250109S0219.fits.bz2	N20250109S0247.fits.bz2	N20250109S0275.fits.bz2
N20250109S0071.fits.bz2	N20250109S0136.fits.bz2	N20250109S0164.fits.bz2	N20250109S0192.fits.bz2	N20250109S0220.fits.bz2	N20250109S0248.fits.bz2	N20250109S0276.fits.bz2
N20250109S0072.fits.bz2	N20250109S0137.fits.bz2	N20250109S0165.fits.bz2	N20250109S0193.fits.bz2	N20250109S0221.fits.bz2	N20250109S0249.fits.bz2	N20250109S0277.fits.bz2
N20250109S0073.fits.bz2	N20250109S0138.fits.bz2	N20250109S0166.fits.bz2	N20250109S0194.fits.bz2	N20250109S0222.fits.bz2	N20250109S0250.fits.bz2	N20250109S0278.fits.bz2
N20250109S0074.fits.bz2	N20250109S0139.fits.bz2	N20250109S0167.fits.bz2	N20250109S0195.fits.bz2	N20250109S0223.fits.bz2	N20250109S0251.fits.bz2	N20250109S0279.fits.bz2
N20250109S0075.fits.bz2	N20250109S0140.fits.bz2	N20250109S0168.fits.bz2	N20250109S0196.fits.bz2	N20250109S0224.fits.bz2	N20250109S0252.fits.bz2	N20250109S0280.fits.bz2
N20250109S0076.fits.bz2	N20250109S0141.fits.bz2	N20250109S0169.fits.bz2	N20250109S0197.fits.bz2	N20250109S0225.fits.bz2	N20250109S0253.fits.bz2	N20250109S0281.fits.bz2
N20250109S0077.fits.bz2	N20250109S0142.fits.bz2	N20250109S0170.fits.bz2	N20250109S0198.fits.bz2	N20250109S0226.fits.bz2	N20250109S0254.fits.bz2
N20250109S0078.fits.bz2	N20250109S0143.fits.bz2	N20250109S0171.fits.bz2	N20250109S0199.fits.bz2	N20250109S0227.fits.bz2	N20250109S0255.fits.bz2
N20250109S0079.fits.bz2	N20250109S0144.fits.bz2	N20250109S0172.fits.bz2	N20250109S0200.fits.bz2	N20250109S0228.fits.bz2	N20250109S0256.fits.bz2
N20250109S0080.fits.bz2	N20250109S0145.fits.bz2	N20250109S0173.fits.bz2	N20250109S0201.fits.bz2	N20250109S0229.fits.bz2	N20250109S0257.fits.bz2
N20250109S0081.fits.bz2	N20250109S0146.fits.bz2	N20250109S0174.fits.bz2	N20250109S0202.fits.bz2	N20250109S0230.fits.bz2	N20250109S0258.fits.bz2
```


See what the mef_extract.py script does.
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
> python mef_extract.py --mefdir data_from_archive/20240425 --outdir indata/20240425 20240425
```
Normally the script will properly account for the flats taken each night.  There should be 30 flat exposures" 10 flat offs, 10 flat ons for the H-band, and 10 flat ons for the K-band.  The script `mef_extract.py` will try to match the obsnumbers of the separate H- and K-band flat ons since the Pipeline assumes each exposure is taken both in the H- and K-band.  If the wrong number of flats were taken, you might see a message that says:
```
It appears the H and K band FLAT ONs are not part of distinct sets of FLAT ONs for each band.  Will not modify FLAT ONs  Use the argument --disable-match-flats to turn flat matching off.
```

If this occurs you could possibly copy flats from an adjacent night, or you can
try to disable flat matching using the `--disable-match-flats` argument.  Beware that running with `--disable-match-flats` assumes that the H- and K-band flats have the same obsnumbers, and you don't want to run it normally.  Ask someone for help if you do not know what this means.
```
> python mef_extract.py --mefdir data_from_archive/20240425 --outdir indata/20240425 --disable-match-flats 20240425
```

# Create the data logs

Construct a log of all the raw data in a night from the FITS headers.  This is later used by the Pipeline to identity what each exposure is for being processed by the Pipeline recipes.  Run the following script on each night.

```
> python make_dtlog.py 20240425
```
This will make the file `indata/20240425/IGRINS_DT_Log_20240425-1_H.txt`.  Opening it up and you will see something like this that lists every exposure in a night:
```
IGRINS Observation Log - H band
FILENAME,OBSTIME,GROUP1,GROUP2,OBJNAME,OBJTYPE,FRAMETYPE,EXPTIME,ROTPA,RA,DEC,AM
SDCH_20250109_0053.fits,02:22:06.27,1,1,Dark,DARK,-,23.45,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0055.fits,02:28:11.29,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0056.fits,02:28:36.93,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0057.fits,02:29:02.26,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0058.fits,02:29:27.74,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0059.fits,02:29:53.13,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0060.fits,02:30:18.63,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0061.fits,02:30:43.99,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0062.fits,02:31:09.57,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0063.fits,02:31:34.87,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0064.fits,02:32:00.45,1,1,GCALflat,FLAT,OFF,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0065.fits,02:32:32.71,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0066.fits,02:32:58.30,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0067.fits,02:33:23.71,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0068.fits,02:33:49.25,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0069.fits,02:34:14.60,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0070.fits,02:34:40.11,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0071.fits,02:35:05.54,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0072.fits,02:35:31.14,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0073.fits,02:35:56.53,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0074.fits,02:36:22.40,1,1,GCALflat,FLAT,ON,6.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0075.fits,02:36:54.42,1,1,GCALflat,FLAT,OFF,30.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0076.fits,02:38:12.58,1,1,GCALflat,FLAT,OFF,30.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0077.fits,02:39:31.10,1,1,GCALflat,FLAT,OFF,30.0,-9999.00,00:00:00.000,00:00:00.00,1.00
SDCH_20250109_0078.fits,02:40:49.28,1,1,GCALflat,FLAT,OFF,30.0,-9999.00,00:00:00.000,00:00:00.00,1.00
```
Repeat the above steps to create data logs for every night.