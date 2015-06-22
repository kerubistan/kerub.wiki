## Linux tools to manage hosts

These linux commands/packages can be useful to help manage the hosts without having to develop and deploy additional software packages.

| package | base package | distros | use |
|---------|--------------|---------|-----|
| dmidecode | no | all except raspbian | :information_source: Get hardware info |
| bridge-utils | no | all | :wrench: Setup virtualization bridge |
| vmstat | yes | all | :signal_strength: get usage statistics |
| lspci | yes | all except raspbian  | :information_source: Get hardware info - PCI cards |
| libvirt | no | all | :wrench: manage VMs |
| hdparm | yes | all | :information_source: get hardware info - local storage |
| yum | yes | fedora < 22, centos, rhel | :wrench: package handler frontend | 
| dnf | yes | fedora >= 22 | :wrench: package handler frontend from fedora 22 on | 
| rpm | yes | fedora, centos, rhel | :information_source: list installed packages | 
| apt | yes | debian, ubuntu | :wrench: package handler frontend |
| dpkg | yes | debian, ubuntu | :information_source: list installed packages |
| taskset | yes | all | :wrench: set affinity of management processes |
| iptables | yes | all | :wrench: fencing lost hosts |

## Distro Detection

See package [com.github.K0zka.kerub.host.distros](https://github.com/K0zka/kerub/tree/master/src/main/kotlin/com/github/K0zka/kerub/host/distros)

