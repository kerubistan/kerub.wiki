## Scheduler

The scheduler have to care about allocating physical resources for the virtual resource's needs. That is:
 - Where VMs should be started and run
 - Where storage should be allocated for disks
 - Where does the network have enough free capacity to serve the needs of the new VM

The scheduler will use all of this data to make decisions:
 - VM data including all [expectations](UserExpectationsConcept)
 - Host data
 - History data for both VM and host

### Scheduling

#### Starting several VM's in one operation

When starting several virtual machines, the scheduler should make a single decision rather than one by one.

#### Thinking ahead

The scheduler should take possile future events in account when making decision on the allocation of the virtual resources.
 - For example if all of the capacity is dedicated, then there is no capacity left for migration.
 