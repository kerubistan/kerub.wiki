Most IaaS system uses some host agent software. oVirt uses a python program (vdsm), CloudStack runs a java program. Most of the data transfer between the hosts and the nodes go through http.

There are two main reasons to drop the host agent:

1. simplify architecture and deployment
1. use ssh as communication protocol - this gives a continuous, encrypted connection with multiple concurrent channels for retrieving data, streaming results and running commands

There are some minor positive effects:

1. saved memory and CPU usage on the host
1. maybe more importantly: saved CPU-usage on the controller

Challenges with the approach:

1. All OS-specific code needs to be hosted by the controller (see [linux tools](LinuxTools))