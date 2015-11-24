## Chassis Manufacturer Expectation

* Behavior: asks the planner to run the virtual machine on a host built by the provided manufacturer
* Useful for: safety
* Applies to: virtual machines
* Test stories:
* Status: not implemented

json example:
```
{
 "@type" : "host-chassis-manufacturer",
 "level" : "Want",
 "manufacturer" : "EUGENE CUCKOO MICROSYSTEMS"
}
```