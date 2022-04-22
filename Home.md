# Tips for handling really large (Ms of files) restorations:

- At least until the resolution of [this issue](https://github.com/broadinstitute/imaging-backup-scripts/issues/19) but possibly beyond, our recommendation is to break the restoration into batches by subdividing prefixes until each prefix has hopefully less than 1M files; [StorageLens](https://s3.console.aws.amazon.com/s3/lens/dashboard/default-account-dashboard)'s Prefix tab can help with this (paid AWS add on, but we find it worth the cost). 

  - You may need to figure out a couple different recursion levels for this to work - ie each image directory individually, each analysis directory individually, then all the rest of the workspace at the subfolder (ie pipelines, load_data_csvs) level. Each project will be a little different. Set all of this up in your `dirlist.txt` file (see below) before getting started.

  - To programmatically make a list of subdirectories that's easy to pipe into parallel or some other job manager, you may find this easy ` aws s3 ls s3://bucket/prefix1/prefix2/ | tr ' ' '\n' | grep / >dirlist.txt` - don't forget the trailing slash!

- If you need to do the restorations in a hurry, you can check out a large AWS machine and then use parallel to run many batches simultaneously; we've run 8 (each with theoretically 8 workers, but based on CPU usage percentages we are not sure if that's true) without running up against API restoration "Slow down" errors, and with ~60 batches running in parallel our error rate seems to be 15ish percent. If you do find you're running enough jobs that you're hitting errors, you can rerun the jobs in restore_intelligent by passing in the logfile from run 1. If you're seeing errors in a second round, you can run a third, etc, though you can also retry errors in the same run with the `--retry_once` flag. 

  - Example command for round 1: 

    `parallel -j4 --bar python3 restore_intelligent.py bucket prefix1/prefix2/{1} --logfile {1}_output.csv :::: dirlist.txt`

  - Example command for round 2: 

    `parallel -j4 --bar python3 restore_intelligent.py bucket {1}_output.csv --is_logfile --retry_once --logfile {1}_retry_output.csv :::: dirlist.txt`

***
If you're doing a LOT of batches, it can be nice to have a status update script - an example for one (assuming you follow the file structure above) is below. Save it to your machine and then run with `python3` or `python` `status_update.py`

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

***

The following script can be run to analyze the results of a round 1 and 2, and set up for a final round 3:
```
import glob
import pandas

all_csvs =  glob.glob('**/**.csv',recursive=True)
all_csvs.sort()
csv_dict = {}
for eachcsv in all_csvs:
    if eachcsv != 'retryerrors.csv':
        df=pandas.read_csv(eachcsv,low_memory=False)
        if 'retry' in eachcsv:
            df['Attempt']=2
        else:
            df['Attempt']=1
        csv_dict[eachcsv]=df

master_df = pandas.concat(csv_dict,ignore_index=True)

total_calls = master_df.shape[0]

att1 = master_df.query('Attempt == 1')
att2 = master_df.query('Attempt == 2')

unique_keys = att1['key'].unique().shape[0]

calls_in_att1s = att1.shape[0]
calls_in_att2s = att2.shape[0]

att_1_grouped = att1.groupby('status').count()

errors_in_att1s = att_1_grouped['key']['ERROR']
att1s_already_in_proc = att_1_grouped['key']['IN_PROGRESS']
att1s_already_restored = att_1_grouped['key']['RESTORED']
att1s_requested = att_1_grouped['key']['REQUESTED']

errors_in_att2s = att2.groupby('status').count()['message']['ERROR']

errors_round_1 = "{:.03%}".format(float(errors_in_att1s)/float(calls_in_att1s))
requests_round_1 = "{:.03%}".format(float(att1s_requested)/float(calls_in_att1s))
inproc_round_1 = "{:.03%}".format(float(att1s_already_in_proc)/float(calls_in_att1s))
restored_round_1 = "{:.03%}".format(float(att1s_already_restored)/float(calls_in_att1s))
errors_round_2 = "{:.03%}".format(float(errors_in_att2s)/float(calls_in_att2s))

print(f"In round 1, there were {calls_in_att1s} calls, {unique_keys} which were unique. This number does not reflect runs that started but were killed or errored out before writing a final output CSV; those calls may lead to a higher number of objects seeming to already be restored or in process.")
print(f"{att1s_already_restored} ({restored_round_1}) were already restored and {att1s_already_in_proc} ({inproc_round_1}) may have been duplicates (of counted or uncounted runs) as they were listed as already in process")
print(f"{att1s_requested} ({requests_round_1}) were sucessfully requested to be restored and {errors_in_att1s} ({errors_round_1}) returning an error ") 
print(f"In round 2, there were {calls_in_att2s} calls with {errors_in_att2s} returning an error ({errors_round_2}). These will now be saved for round 3 attempts.")

set_up_att_3 = att2.query('status == "ERROR"')
set_up_att_3.to_csv('retryerrors.csv',index=False)
```