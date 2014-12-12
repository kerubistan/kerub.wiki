## User expectations

A **user expectation** is a new, experimental concept. Users can define what expectations do they have against the service they have from the infrastructure cloud.

Examples for such expectations are:

* On a mission-critical relational database, you value data safety. In such cases you can define a user expectation against the disk of the virtual machine. You can either require redundancy, or even out-of the box redundancy, backup frequency, etc. Alternatively you can define the durability of the data and the service should calculate based on the reliability information available about the existing hardware.
* In typical java web clustering with session replication, web containers are grouped in session replication groups. In order to preserve session data, you can define a user requirement against the group of virtual machines that at most one of those can be down at a time and they must not be on the same host.
