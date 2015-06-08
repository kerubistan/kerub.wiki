## Scheduler

The scheduler have to care about allocating physical resources for the virtual resource's needs. That is:
 - Where should VMs be started and run
 - Where should storage be allocated for disks
 - Where does the network have enough free capacity to serve the needs of the new VM

The scheduler will use all of this data to make decisions:
 - VM data including all [expectations](UserExpectationsConcept)
 - Host data
 - History data for both VM and host
