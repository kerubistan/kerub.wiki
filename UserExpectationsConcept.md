## User expectations

A **user expectation** is a new, experimental concept. Users can define what expectations do they have against the service they have from the infrastructure cloud.

Examples for such expectations are:

* On a mission-critical relational database, you value data safety. In such cases you can define a user expectation against the disk of the virtual machine. You can either require redundancy, or even out-of the box redundancy, backup frequency, etc. Alternatively you can define the durability of the data and the service should calculate based on the reliability information available about the existing hardware.
* In typical java web clustering with session replication, web containers are grouped in session replication groups. In order to preserve session data, you can define a user requirement against the group of virtual machines that at most one of those can be down at a time and they must not be on the same host.

There are [some expectation types already defined](https://github.com/K0zka/kerub/tree/master/src/main/kotlin/com/github/K0zka/kerub/model/expectations) in the git repository.

Since the user requirements are described by expectations on the virtual resources, nor the user, nor the operator have direct control over the implementation of those requirements, like exactly which host will run the VMs, where the storage is, etc.

One can think of this as the filesystem over the block device: users have to give up control over the small details like on which actual block the data is stored and how the storage device is controlled, but they get a simple and portable API known as posix file system to work with.