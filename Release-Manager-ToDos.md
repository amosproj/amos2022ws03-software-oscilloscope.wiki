# Create Release Candidate

##  Get changes from last release to current release candidate:
- go to releases: https://github.com/amosproj/amos2022ws03-software-oscilloscope/releases
- draft a new release
- create new tag: sprint-0x-release-candidate
- as previous tag use previous release tag: sprint-0x-release 
- click: generate release notes
- copy generated release notes to paste it in PR as comment
- leave the page without publishing  


## Create new PR
- create a PR from dev to int
- name: sprint-0x-release-candidate
- add label: release-candidate
- add generated release notes as comment
- merge and close PR

## Create Release
- if the release candidate was accepted, create a new PR this time from int to main
- name: sprint-0x-release
- label: release
- get changes like before and add as comment in PR
- merge and close PR

