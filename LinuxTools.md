## Linux tools to manage hosts

These linux commands/packages can be useful to help manage the hosts without having to develop and deploy additional software packages.

| package | base package | distros | use |
|---------|--------------|---------|-----|
| dmidecode | no | all | Get hardware info |
| bridge-utils | no | all | Setup virtualization bridge |
| vmstat | yes | all | get usage statistics |
| lspci | yes | all | Get hardware info - PCI cards |
| libvirt | no | all | manage VMs |
| hdparm | yes | all | get hardware info - local storage |
| yum | yes | fedora < 22, centos, rhel | package handler frontend | 
| dnf | yes | fedora >= 22 | package handler frontend from fedora 22 on | 
| rpm | yes | fedora, centos, rhel | list installed packages | 
| apt | yes | debian, ubuntu | package handler frontend |
| dpkg | yes | debian, ubuntu | list installed packages |
| taskset | yes | all | set affinity of management processes |
| iptables | yes | all | fencing lost hosts |

## Distro Detection

See package [com.github.K0zka.kerub.host.distros](https://github.com/K0zka/kerub/tree/master/src/main/kotlin/com/github/K0zka/kerub/host/distros)

