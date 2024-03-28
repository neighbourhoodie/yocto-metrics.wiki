# Setting up Metrics view report

## Links
* Example report: https://autobuilder.yocto.io/pub/non-release/patchmetrics/index-full.html
* Data: [Data in metrics repo](https://git.yoctoproject.org/yocto-metrics/)
* Report code: [Code in yocto-autobuilder-helper](https://git.yoctoproject.org/yocto-autobuilder-helper/tree/scripts/patchmetrics-generate-chartdata)
* Notes: [Google docs](https://docs.google.com/document/d/175Hd3W_OGtf0YgX7vaQF5juyFniqiK2Lsj2W9Is8MY8/edit)

## Setup

### Clone repo

Clone both the report and data repo:
```bash
# clone yocto-autobuilder-helper from Neighbourhoodie fork
git clone https://github.com/neighbourhoodie/yocto-autobuilder-helper.git

# clone yocto-metrics from Neighbourhoodie fork
git clone https://github.com/neighbourhoodie/yocto-metrics.git

```

### Generate chart data

At first we have to generate the necessary data for the charts. For this we have to go the autobuilder repo and generate chart data.
```bash
# Go to your local clone of the autobuilder repo
cd yocto-autobuilder-helper
```

#### Patch metrics data

Make sure to add your local path to the `yocto-metrics` repo.
```bash
# Then run the following to generate the data and save it in your local yocto-metrics repo
./scripts/patchmetrics-generate-chartdata --json "YOUR_LOCAL_PATH/yocto-metrics/patch-status.json" --outputdir "YOUR_LOCAL_PATH/yocto-metrics/patch-status/"

```

#### CVE chart data
Next you'll need to generate CVE chart data by running the following. Again please note to add your local path to the `yocto-metrics` repo.

```bash
./scripts/cve-generate-chartdata --json "YOUR_LOCAL_PATH/yocto-metrics/cve-count-byday.json" --resultsdir "YOUR_LOCAL_PATH/yocto-metrics/cve-check/"
```

#### CVE report data

The following is for generating CVE report data. **Note that CVE data needs to be generated for each branch.** The following is an example showing data generated for the `master` branch. You will need to run this for every branch you need CVE data for. 

:mega: **Replace `master` for other relevant branch names and `1709622082` for respective json file names.**
The branch names and data are listed [here](https://git.yoctoproject.org/yocto-metrics/tree/cve-check).

```bash
./scripts/cve-report.py "YOUR_LOCAL_PATH/yocto-metrics/cve-check/master/1709622082.json" > "YOUR_LOCAL_PATH/yocto-metrics/patch-status/cve-status-master.json"
```

For Jacoba it is
```sh
./scripts/cve-report.py "../yocto-metrics/cve-check/master/1709622082.json" > "../yocto-metrics/patch-status/cve-status-master.json"
./scripts/cve-report.py "../yocto-metrics/cve-check/dunfell/1709619021.json" > "../yocto-metrics/patch-status/cve-status-dunfell.json"
./scripts/cve-report.py "../yocto-metrics/cve-check/kirkstone/1709619448.json" > "../yocto-metrics/patch-status/cve-status-kirkstone.json"
./scripts/cve-report.py "../yocto-metrics/cve-check/nanbield/1709620787.json" > "../yocto-metrics/patch-status/cve-status-nanbield.json"
```

### View chart

Once the chart data is created you can run the chart html files in the `yocto-metrics` repo as follows:
```bash
# Go to your local clone of the yocto-metrics repo
cd yocto-metrics

# open the chart html file in your browser
open ./patch-status/index-full.html

```

Note: If the `index-full.html` throws CORS error you can run the file through VSCode's Live Server.