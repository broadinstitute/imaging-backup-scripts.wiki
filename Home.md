# Tips for handling really large (Ms of files) restorations:

- At least until the resolution of [this issue](https://github.com/broadinstitute/imaging-backup-scripts/issues/19) but possibly beyond, our recommendation is to break the restoration into batches by subdividing prefixes until each prefix has hopefully less than 1M files; [StorageLens](https://s3.console.aws.amazon.com/s3/lens/dashboard/default-account-dashboard)'s Prefix tab can help with this (paid AWS add on, but we find it worth the cost). 

  - You may need to figure out a couple different recursion levels for this to work - ie each image directory individually, each analysis directory individually, then all the rest of the workspace at the subfolder (ie pipelines, load_data_csvs) level. Each project will be a little different. Set all of this up in your `dirlist.txt` file (see below) before getting started.

  - To programmatically make a list of subdirectories that's easy to pipe into parallel or some other job manager, you may find this easy ` aws s3 ls s3://bucket/prefix1/prefix2/ | tr ' ' '\n' | grep / >dirlist.txt` - don't forget the trailing slash!

- If you need to do the restorations in a hurry, you can check out a large AWS machine and then use parallel to run many batches simultaneously; we've run 8 (each with theoretically 8 workers, but based on CPU usage percentages we are not sure if that's true) without running up against API restoration "Slow down" errors, and with ~60 batches running in parallel our error rate seems to be 15ish percent. If you do find you're running enough jobs that you're hitting errors, you can rerun the jobs in restore_intelligent by passing in the logfile from run 1. If you're seeing errors in a second round, you can run a third, etc, though you can also retry errors in the same run with the `--retry_once` flag. 

  - Example command for round 1: 

    `parallel -j4 --bar python3 restore_intelligent.py bucket prefix1/prefix2/{1} --logfile {1}_output.csv :::: dirlist.txt`

  - Example command for round 2: 

    `parallel -j4 --bar python3 restore_intelligent.py bucket {1}_output.csv --is_logfile --retry_once --logfile {1}_retry_output.csv :::: dirlist.txt`

  -If you're doing a LOT of batches, it can be nice to have a status update script - an example for one (assuming you follow the file structure above) is below. Save it to your machine and then run with `python3` or `python` `status_update.py`

```
import subprocess
import os

count = 0
linecount = 0
retrycount = 0 
retrylinecount = 0

dirlist = os.listdir()
workspace_list = os.listdir('workspace')
dirlist += ['workspace/'+x for x in workspace_list]

csvlist = [x for x in dirlist if 'output.csv' in x]
retrylist = [x for x in csvlist if 'retry' in x]

for eachcsv in csvlist:
    rows = subprocess.Popen(['wc','-l',eachcsv],stdout=subprocess.PIPE).stdout.readline().decode()
    if eachcsv in retrylist:
        retrycount += 1
        try:
            retrylinecount += int(rows.split(' ')[0])-1
        except:
            print(f"Could not parse {eachcsv}")
    else:
        count +=1
        try:
            linecount += int(rows.split(' ')[0])-1
        except:
            print(f"Could not parse {eachcsv}")

print(f"{count} batches with {linecount} files finished a first pass, {retrycount} batches with {retrylinecount} re-attempted files finished a second pass")
```
