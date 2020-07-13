# Before you start, 
Refer to https://www.youtube.com/watch?v=fS-xhhxz8dY
Official Website: https://www.okd.io/minishift/
Because I use Mac, First install xhyve then:

# install hyperkit
$ brew reinstall hyperkit
# install docker driver for hyperkit
$ brew install docker-machine-driver-hyperkit
# install minishift
$ brew cask install minishift
# force update minishift
$ brew cask install --force minishift
# start minishift
$ minishift start --vm-driver hyperkit
 - Once I start this command I will get: Starting Minishift VM ..... FAIL E0701 ...
 - To get the right permission to execute Docker, do: sudo chown root:wheel /usr/local/bin/docker-machine-driver-hyperkit && sudo chmod u+s /usr/local/bin/docker-machine-driver-hyperkit 

# Getting starting with the CLI
https://docs.openshift.com/container-platform/4.2/cli_reference/openshift_cli/getting-started-cli.html