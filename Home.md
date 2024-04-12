Welcome to the yocto-metrics wiki!

## CVE patch: Contributing through mailing lists
:mega: Please read this for creating a CVE patch:
[See Yocot Contributing guides](https://docs.yoctoproject.org/dev/contributor-guide/submit-changes.html#contributing-changes-to-a-component)


- [ ] `git branch --edit-description`
// better use a branchname here but this didn't work
- [ ] `git format-patch --cover-letter --cover-from-description=auto <COMMIT>` 

_you can add `-s` tag after format-patch if you did not add sign-off when making the commits. For yocto project we need to add sign-off_
- [ ] `git send-email --to MAILING_LIST_EMAIL --reply-to engineering@neighbourhood.ie *.patch`

_instead of *.patch you can specify patch file names_

** Note: For git email configurations, please use your `thehoodiefirm.com` email for `smtpuser` and create [gmail app password](https://support.google.com/accounts/answer/185833?hl=en) for `smtppass`. Remove all spaces for the generated app password.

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

