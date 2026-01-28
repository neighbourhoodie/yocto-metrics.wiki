Welcome to the yocto-metrics wiki!

## CVE patch: Contributing through mailing lists
:mega: Please read this for creating a CVE patch:
[See Yocto Contributing guides](https://docs.yoctoproject.org/dev/contributor-guide/submit-changes.html#contributing-changes-to-a-component)

### Creating patches and sending them

- [ ] `git commit -s` 
The -s option of git commit adds a “Signed-off-by:” line to your commit message. 

- [ ] `git branch --edit-description`
// better use a branchname here but this didn't work
- [ ] `git format-patch --subject-prefix='master][PATCH' --cover-letter --cover-from-description=auto <COMMIT>` 

_you can add `-s` tag after format-patch if you did not add sign-off when making the commits. For yocto project we need to add sign-off_
- [ ] `git send-email --to MAILING_LIST_EMAIL --cc engineering@neighbourhood.ie --reply-to engineering@neighbourhood.ie *.patch`

Instead of *.patch you can specify patch file names. For --to and --cc options, repeat for each user you want on the to/cc list. 

**Note:** For git email configurations, please use your `thehoodiefirm.com` email for `smtpuser` and create [gmail app password](https://support.google.com/accounts/answer/185833?hl=en) for `smtppass` (make sure you have 2 factor verification set up for this to work). Remove all spaces for the generated app password.
Yocto guideline on email setup is [here](https://docs.yoctoproject.org/dev/contributor-guide/submit-changes.html#setting-up-git-to-send-email).

### Responding to change requests

- [ ] `git commit -s`: Commit the new changes to the code
- [ ] `git format-patch -v2 -1 COMMIT_NUMBER`: Add commit number which contains the new changes. If there are multiple commits, remove the `-1`. This will create patch files for all the commits ahead of the mentioned number. Also note `v2` indicates the number of versions or iterations of your changes. In this example it is the second version, you can change the number accordingly.
- [ ] `git send-email --to MAILING_LIST_EMAIL --in-reply-to MESSAGE_ID --cc engineering@neighbourhood.ie --reply-to engineering@neighbourhood.ie *.patch`
The message ID in Gmail can be found by clicking on the specific email you want to reply to and clicking on 'Show original'.
Make sure to add anyone (by --cc or --to) who may have commented on the patch from the mailing list to keep them in the loop. 

---
### For larger patch series it is preferable to send a pull request that not only includes the patch but also a pointer to a branch that can be pulled from.

Documentation on contributing to yocto: https://docs.yoctoproject.org/contributor-guide/submit-changes.html#using-scripts-to-push-a-change-upstream-and-request-a-pull

The following **namespaces** have push access to the `yocto-metrics` and `yocto-autobuilder-helper` repo:
* contrib/albaherrerias/*
* contrib/ninette/*
* contrib/jacobabrandner/*

## Pushing commit to remote repo
Go to the relevant local repository and push your commit in the following format:
```bash
git push git@push.yoctoproject.org:REPO_NAME LOCAL_BRANCH:NAMESPACE/BRANCH_NAME
```
For `yocto-metrics` for example, the command will be like this:

```bash
git push git@push.yoctoproject.org:yocto-metrics patch-status-improvements-contrib:contrib/ninette/patch-status-improvements-contrib
```

## Create and share Pull request

After committing changes to the remote repo, you can create Pull request patch files with the following:

```bash
LOCAL_PATH/poky/scripts/create-pull-request -u REMOTE_REPO -s "PR_TITLE"
```

For example for `yocto-metrics` it will be like this:
```bash
~/poky/scripts/create-pull-request -u https://git.yoctoproject.org/yocto-metrics/ -s "M10: Metrics view"
```

The patch files can be emailed to yocto team through their mailing list or internally through NH sales team.



# Generate CVE report
# Setting up Metrics view report

## Links
* Example report: https://autobuilder.yocto.io/pub/non-release/patchmetrics/index.html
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
./scripts/cve-report.py "YOUR_LOCAL_PATH/yocto-metrics/cve-check/master/<TIMESTAMP>.json" > "YOUR_LOCAL_PATH/yocto-metrics/patch-status/cve-status-master.json"
```

For Jacoba it is
```sh
./scripts/cve-report.py "../yocto-metrics/cve-check/master/1709622082.json" > "../yocto-metrics/patch-status/cve-status-master.txt"
./scripts/cve-report.py "../yocto-metrics/cve-check/dunfell/1712037647.json" > "../yocto-metrics/patch-status/cve-status-dunfell.txt"
./scripts/cve-report.py "../yocto-metrics/cve-check/kirkstone/1712038549.json" > "../yocto-metrics/patch-status/cve-status-kirkstone.txt"
./scripts/cve-report.py "../yocto-metrics/cve-check/nanbield/1712040349.json" > "../yocto-metrics/patch-status/cve-status-nanbield.txt"
```

### View chart

Once the chart data is created you can run the chart html files in the `yocto-metrics` repo as follows:
```bash
# Go to your local clone of the yocto-metrics repo
cd yocto-metrics

# open the chart html file in your browser
open ./patch-status/index.html

```

Note: If the `index.html` throws CORS error you can run the file through VSCode's Live Server.

## Sending patches to Yocto that are not CVE work

### Prerequisites:
#### Find the mailing list

There are several methods to search the correct one, make good use of google, also this guide has some emails https://docs.yoctoproject.org/contributor-guide/submit-changes.html. In our past experiences:
- `yocto-autobuilder-helper` was sent to `yocto-patches@lists.yoctoproject.org` (we discovered the prefix `[yocto-autobuilder-helper]` was being used there https://lists.yoctoproject.org/g/yocto-patches/messages)
- `openembedded-core` was sent to `openembedded-core@lists.openembedded.org`. https://www.openembedded.org/wiki/Mailing_lists https://lists.openembedded.org/g/openembedded-core/messages

#### Subscribe to the mailing list with the email address you will send the patches from (otherwise it won't allow you)

You can do it in their front-end, like I did. Go to the website (you need to find the correct one, but should look like this one `https://lists.yoctoproject.org`), create a user, log in, press the big button to subscribe.

They describe a way to subscribe via email that I have not tried, but I guess should be easy to do.

#### Sign the commits

This is important. Each commit should be signed. This can be done like `git commit -s` or something along those lines, as described in https://docs.yoctoproject.org/contributor-guide/submit-changes.html

In the body of each commit there should be a line similar to this: `Signed-off-by: Alex Feyerke <alex@neighbourhood.ie>`

#### Configure your git to be able to send emails

Follow the guide to do so https://docs.yoctoproject.org/dev/contributor-guide/submit-changes.html#set-up-git 

For example, when I `cat .gitconfig`, I have the following section:
```sh
[sendemail]
	smtpserver = smtp.gmail.com
	smtpserverport = 587
	smtpencryption = tls
	smtpuser = alba@thehoodiefirm.com
	smtppass = <PASSWORD>
```
I don't recall where I got the `<PASSWORD>` but I'm guessing I followed the guide. I can tell you is not the password I use to login into my email, it's just a random string.

I remember I had problems setting the `neighbourhood.ie` address so I recommend you do `thehoodiefirm`

### The actual steps

#### 1. Edit the description of the branch

We did it but I'm unsure if this is shown in their end, to be honest. But this is explained in the guide so we did it.

`cd` into the project and place yourself in the correct branch
```sh
git branch --edit-description
```
This will open a file where you briefly describe the content of the work done, a line or two are enough.

#### 2. Create the patches and cover letter

This will create a cover letter patch and a patch file for each commit. 

So, for example, the following command on a branch that has 4 commits more than the `main` branch
```sh
# in our case we replaced <BRANCH> with `main`
git format-patch <BRANCH> --subject-prefix='yocto-autobuilder-helper][PATCH' --cover-letter --cover-from-description=auto
```

Produce the following:
```
0000-cover-letter.patch
0001-dashboard-update-to-unify-styles-with-CVE-Patch-Metr.patch
0002-dashboard-bugzilla-update-to-unify-styles-with-CVE-P.patch
0003-dashboard-bugtriage-update-to-unify-styles-with-CVE-.patch
0004-abint-update-to-unify-styles-with-CVE-Patch-Metrics-.patch
```

The `--subject-prefix=` option should be modified to match the mailing list you want to send the patches to. Some require prefixes, some don't. I recommend you to see what their messages look like and search for the specific part of the project you're sending patches to. Based in our past experience:
- In `yocto-autobuilder-helper` we used `--subject-prefix='yocto-autobuilder-helper][PATCH'` 
- In `openembedded-core` we used `--subject-prefix='[PATCH]'` 

#### 3. Modify the cover letter

On the body of the cover letter, place a longer description of all the changes introduced.

#### 4. Send the emails

It will send an email for each patch file. We decided to list the patch files but you can replace for a shorter `*.patch`:

```sh
git send-email --to <MAILING-LIST> --cc engineering@neighbourhood.ie --reply-to engineering@neighbourhood.ie 0000-cover-letter.patch 0001-dashboard-update-to-unify-styles-with-CVE-Patch-Metr.patch 0002-dashboard-bugzilla-update-to-unify-styles-with-CVE-P.patch 0003-dashboard-bugtriage-update-to-unify-styles-with-CVE-.patch 0004-abint-update-to-unify-styles-with-CVE-Patch-Metrics-.patch
```

It asked us the following, just press enter.
```
Which 8bit encoding should I declare [UTF-8]?
```

It will ask you confirmation for each email.

At the end, you can verify that the emails went through if you go to the front-end mailing list websites, like https://lists.openembedded.org/g/openembedded-core/messages. It might take a few minutes to show up, so don't be like me and be patience. It should also show you in your gmail inbox as it has been sent to `engineering@neighbourhood.ie`. Check your `All mail` and `Spam` folders because sometimes they land there.

Voilà 🎊 