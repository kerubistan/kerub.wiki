All IaaS software use SQL databases. OpenStack and CloudStack use MySQL, oVirt uses PostgreSQL, OpenNebula either MySQL or SQLLite.

In Kerub the data store layer is a document store, which allows complex data structures retrieved in a single request in a very simple way. This removes complexity from the storage implementation of very rich datamodel like [expectations](UserExpectationsConcept), VM devices, etc.
