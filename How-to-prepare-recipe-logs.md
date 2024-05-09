To run the pipeline, you need to have a file describing recipes to be used to each group of observations.
A helper script is available to ease this task. However, this script is never meant to be complete nor comprehensive. A lot of manual tweaking is still required. This step won't necessary if the IGRINS data-taking package correctly records all the relevant information in the future.

```sh
> python igr_pipe.py prepare-recipe-logs 20140525 --populate-group1
A draft version of the recipe log is written to 'recipe_logs/20140525.recipes.tmp'.
Make an adjustment and rename it to 'recipe_logs/20140525.recipes'.
```

This will read in the file "indata/20140525/IGRINS_DT_Log_20140525-1_H.txt" and make a draft version of recipe logs at 'recipe_logs/20140525.recipes.tmp'. You should change this.

Often, the original DT_log file does not contain enough information thus the recipe log is incomplete or wrong, which needs to be fixed by a user.

The recipe log should have a form like below.

```
OBJNAME, OBJTYPE, GROUP1, GROUP2, EXPTIME, RECIPE, OBSIDS, FRAMETYPES
# Avaiable recipes : FLAT, THAR, SKY, A0V_AB, STELLAR_AB, EXTENDED_AB
, FLAT, 1, 1, 30.000000,FLAT, 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61, OFF OFF OFF OFF OFF OFF OFF OFF OFF OFF ON ON ON ON ON ON ON ON ON ON
ThAr, ARC, 1, 1, 10.000000,THAR, 62 63 64 65 66,
RCor Bor, TAR, 1, 1, 60.000000,STELLAR_AB, 74 75 76 77, A B B A
26 Ser, STD, 1, 1, 90.000000,A0V_AB, 78 79 80 81, A B B A
...
```

* You need to comment out/delete any lines that is not needed for pipeline (use # to comment out).
* The first line is a header describing each column. The columns you have to take care are RECIPE, OBSIDS and FRAMETYPES.
* As the current Data-taking package does not correctly write GROUP numbers (they are all 1s), the observations are grouped by the OBJNAME, OBJTYPE and EXPTIME. This grouping can be wrong and you need to regroup those observations. 
* FRAMETYPES of ON/OFF and A/B may not be correctly recorded or may be missing, and you need to correct this too. FRAMETYPES are not required for THAR and SKY.

Description of columns

Each line in the recipe log is a set of associated exposures that are stacked and processed by the PLP individually, and has its own associated data reduction products.  Each line has several comma separated columns.

* OBJNAME - Object name for each target or calibration
* OBJTYPE - Type of object.  This can be the following, TAR, STD, FLAT, ARC, or DARK.  TAR is the science targets, and also includes the sky frame(s).  STD is for the (typically A0V) standard stars usually observed for each target.  FLAT is for the flat on and off calibration frames.  ARC was use for arc lamp calibration frames for wavelength calibration, but these are depreciated now as the sky frames are used for the wavelength calibrations.  DARK is for dark calibration frames but the PLP does not need or use these as they were mainly taken as engineering data.  You should comment out any ARC and DARK frames.
* GROUP1 - This is the OBSID given in the filenames for the data reduction products for the target on this line in the recipe log.  Typically this is the first OBSID in the series of exposures taken.  If the value is 1, it will default to the first obsid given in the OBSIDS column
* GROUP2 - This is the OBSID matching GROUP1 for a target's associated standard star which gets used when generating the spec_a0v.fits files.  If the value is 1, it will default to the nearest standard star in the recipe log.
* EXPTIME - The exposure time for each exposure in seconds.
* RECIPE - The recipe for this line.  Either FLAT, SKY, AOV_AB, AOV_ONOFF, STELLAR_AB, STELLAR_ONOFF, EXTENDED_AB, or EXTENDED_ONOFF. See below for details.
* OBIDS - A list of OBSIDS to stack. Each OBSID is an IGRINS exposure and is associated with the filenames found for the raw data in the indata directory.
* FRAMETYPES - The type of frame for each associated OBSID.  It can be either A or B which for targets nodded on slit refer to the nod positions.  For targets where the slit was nodded off onto the sky, or A for on target and B for off target.  For flats, use ON and OFF instead of A and B.


There are various recipe types for each line in the recipe log.  FLAT and SKY are required for each night.

RECIPE types:
* FLAT (required) - Required calibration frames of a flat lamp.  There should be an equal amount of  exposures with the flat lamp ON and OFF (FRAMETYPES).  Set both RECIPE and OBJTYPE to FLAT.
* SKY (required) - At least 1 relatively long exposure (~300 seconds should be good) of just the sky.  The sky frame is used for the wavelength calibration and flexure corrections.  OBJTYPE will be TAR
* A0V_AB - For A0V standard stars nodded on the slit.  The PLP will use optimal extraction.   OBJTYPE will be STD.
* A0V_ONOFF - For standard stars nodded on and off the slit.  This is relatively rare, but has been used for bright standards.  The PLP will use optimal extraction.  OBJTYPE will be STD.
* STELLAR_AB - For stellar (point like) science targets nodded on the slit.  The PLP will use optimal extraction.  OBJTYPE will be TAR.
* STELLAR_ONOFF -  For stellar (point like) science targets nodded on and off the slit.  The PLP will use optimal extraction.   OBJTYPE will be TAR.
* EXTENDED_AB - For non-stellar extended (typically nebular) science targets nodded on the slit.  The PLP will use sum extraction.   OBJTYPE will be TAR.
* EXTENDED_ONOFF - For non-stellar extended (typically nebular) science targets nodded on and off the slit.  The PLP will use sum extraction.  Use this recipe for each position in a slit scan.   OBJTYPE will be TAR.

Depreciated RECIPE types which are no longer used:
* THAR - Was used for ThAr arc lamp calibration exposures for wavelength calibration.  Use SKY exposure(s) instead.
* DARK - Was used for Dark calibration exposures.  Almost never used, except for engineering data.

Do you have your recipe log all set up to run a night?  Next go to [instructions on how to run the pipeline.](How-to-run-pipeline)
