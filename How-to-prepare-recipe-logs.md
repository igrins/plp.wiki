To run the pipeline, you need to have a file describing recipes to be used to each group of observations.
A helper script is available to ease this task

```sh
> python igr_pipe.py prepare-recipe-logs 20140525
A draft version of the recipe log is written to 'recipe_logs/20140525.recipes.tmp'.
Make an adjustment and rename it to 'recipe_logs/20140525.recipes'.
```

This will read in the file "indata/20140525/IGRINS_DT_Log_20140525-1_H.txt" and make a draft version of recipe logs at 'recipe_logs/20140525.recipes.tmp'. You should change this.

