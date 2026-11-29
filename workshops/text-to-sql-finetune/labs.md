# Launching the GPU Labs

How the labs for a session are prepared and removed. Participants do not need this file.

## Before the session

1. **Run the whole notebook once on a real 1g.10gb MIG slice** (the lab each participant gets) and note the times of the baseline, training and second scoring. Adjust `MAX_STEPS`, `TRAIN_ROWS` and `EVAL_ROWS` in the config cell so the parts fit the agenda. Do not run a session untimed.
2. Launch the labs with [labagent](https://github.com/becloudready/labagent): one H100 VM, seven MIG labs, one JupyterLab each.

   ```bash
   labagent compute ssh-key-add --cloud all --name labagent        # one time
   labagent compute offers --cloud shadeform --gpu H100            # what is available now
   labagent launch gpu-notebooks --name text2sql-workshop --dry-run
   labagent launch gpu-notebooks --name text2sql-workshop \
       --param cloud=shadeform --param vendor=<vendor> --param region=<region> --param hours=4
   ```

   The report and `~/.labagent/packs/gpu-notebooks/text2sql-workshop-credentials.csv` hold one URL and login per lab. One H100 gives 7 labs: seats are limited to that.
3. Give each participant one lab (a link and a login). Open one first and confirm the GPU shows a MIG slice.
4. The first cell pip-installs three packages, and the model (about 3 GB) and the dataset download from Hugging Face. Seven labs on one VM share its bandwidth: run the notebook through once before the session to learn how long it takes, and consider warming the Hugging Face cache on the VM.

## After the session

```bash
labagent destroy gpu-notebooks --name text2sql-workshop
```

Shadeform removes the machine after the `hours` that were set, but destroy it as soon as the session ends so it stops billing.

## Known risks

* The notebook installs the latest `trl`, `peft` and `datasets`. A future release can change an API. If the session is far from the last rehearsal, rerun the rehearsal.
* Exact match is strict. A model can write correct SQL that still counts as a miss, so read the "after" table together instead of reading only the percentage.
