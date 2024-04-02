Welcome to the yocto-metrics wiki!

Documentation on contributing to yocto: https://docs.yoctoproject.org/contributor-guide/submit-changes.html

## Add description and creating patch for your commits

1. git branch --edit-description
2. git format-patch --cover-letter --cover-from-description=auto 9c2a03d4
3. git send-email --cover-letter --cover-from-description=auto --to yocto@lists.yoctoproject.org -M 9c2a03d4


git send-email --cover-letter --cover-from-description=auto --to jacoba@neighbourhood.ie -M cve-status