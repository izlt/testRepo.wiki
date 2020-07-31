https://docs.gitlab.com/runner/#development

https://docs.gitlab.com/ee/ci/quick_start/

### Installing Git on RHEL 

`yum install git`
> Installs git on your system from your RHEL distribution's repo

`git --version`
> displays the version of git installed

`def install git`
> Installs git on Fedora

### Understanding the Git File System
Inside `ls .git/`
* COMMIT_EDITMSG: a plaintext file containing messages, in order of the commits
* HEAD: plaintext,reference to the current branch
* config: configuration information about the repo, developers info
* description
* hooks: scripts to be automated 
* index: keeps track of files to be stages
* info: items files to be get ignore'd
* logs: logs for the activities (commit, changes, etc.)
* objects: compressed files hashed versions of the activities that were activities
* refs: reference files for the repo