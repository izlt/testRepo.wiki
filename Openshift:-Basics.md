
# Frequently used terms
**Image** − Kubernetes (Docker) images are the key building blocks of Containerized Infrastructure. As of now, Kubernetes only supports Docker images. Each container in a pod has its Docker image running inside it. When configuring a pod, the image property in the configuration file has the same syntax as the Docker command.

**Project** − They can be defined as the renamed version of the domain which was present in the earlier version of OpenShift V2.

Link: https://docs.openshift.com/container-platform/3.11/dev_guide/projects.html
* Is a Kubernetes namespace with additional annotations
* Is the central vehicle by which access to resources for regular users is managed
* Allows a community of users to organize and manage their content in isolation from other communities.
* Projects can have a separate name, displayName, and description
> Name: a unique identifier for the project and is most visible when using the CLI tools for API. Maximum 63 characters

> displayName: an optional variable, how the project is displayed in the web console
> description: more detailed description 

* Each Project scopes its own set of:
> Objects: Pods, Services, Replications controllers, etc.

> Policies: Rules for which users can or cannot perform actions on objects

> Constraints: Quotas for each kind of object that can be limited

> Service accounts: Services accounts act automatically with designated access to objects in the projects

**Container** − They are the ones which are created after the image is deployed on a Kubernetes cluster node.

**Namespaces** - A Kubernetes namespace provides a mechanism to scope resources in a cluster. In OpenShift Container Platform, a _Project_ is a Kubernetes namespace with additional annotations
Namespaces provide a unique scope for
* Named resources to avoid basic naming collisions
* Delegated management authority to trusted users
* The ability to limit community resource consumption. 

**Node** − A node is a working machine in Kubernetes cluster, which is also known as minion for master. They are working units which can a physical, VM, or a cloud instance.

**Pod** − A pod is a collection of containers and its storage inside a node of a Kubernetes cluster. It is possible to create a pod with multiple containers inside it. For example, keeping the database container and web server container inside the pod.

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