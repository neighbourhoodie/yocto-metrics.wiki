Welcome to the yocto-metrics wiki!

Documentation on contributing to yocto: https://docs.yoctoproject.org/contributor-guide/submit-changes.html

The following **namespaces** have push access to the `yocto-metrics` and `yocto-autobuilder-helper` repo:
* contrib/albaherrerias/*
* contrib/ninette/*
* contrib/jacobabrandner/*

## Pushing commit to remote repo
Go to the relevant local repository and push your commit in the following format:
```bash
git push git@push.yoctoproject.org:REPO_NAME LOCAL_BRANCH:NAMESPACE/BRANCH_NAME
```
So for `yocto-metrics` for example, the command will be like this:

```bash
git push git@push.yoctoproject.org:yocto-metrics patch-status-improvements-contrib:contrib/ninette/patch-status-improvements-contrib
```

## Create and share Pull request

## WIP: Add description and creating patch for your commits

1. git branch --edit-description
2. git format-patch --cover-letter --cover-from-description=auto 9c2a03d4
3. git send-email --cover-letter --cover-from-description=auto --to yocto@lists.yoctoproject.org -M 9c2a03d4


git send-email --cover-letter --cover-from-description=auto --to jacoba@neighbourhood.ie -M cve-status