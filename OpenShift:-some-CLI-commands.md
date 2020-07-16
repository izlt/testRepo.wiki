***
For Web Console, visit https://docs.openshift.com/container-platform/3.11/getting_started/developers_console.html
For CLI, visit https://docs.openshift.com/container-platform/3.11/getting_started/developers_cli.html

***
`oc login`
* Once SSH'ed into the OpenShift master machine, this command is used to log in to OSP in CLI
* Enter the address (https://OPENSHFIT.ADDRESS:8443) - One time Only
* Enter the username and password
`$ oc login <https://api.your-openshift-server.com> --token=<tokenID>`
* With an OAuth token

***
`oc new-project <projectname> --description="<description>" --display-name="<display_name>"`
# Creates a new project and switches to that project afterwards

`oc get projects`
# Lists all projects

`oc get pods`
# Shows a list of pods

`oc get builds`
# Shows build statistics
***
`oc new-app openshift/ruby-20-centos7~https://github.com/<your_github_username>/ruby-ex`
# Creates a new application from the source code (ruby-20-centos7)
# Also creates resources for the application (image stream, build configuration, deployment configuration,& service)
# Schedules the build

***
`oc logs -f bc/ruby-ex`
# looks at the log of the "ruby-ex" git

***

***

***