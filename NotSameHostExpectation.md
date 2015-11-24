## Not Same Host Expectation

* Behavior: asks the planner not to run the virtual machine on the same host with other virtual machines
* Useful for: failover
* Applies to: virtual machines
* Test stories:
* Status: not implemented

json example:
```
{
 "@type" : "not-same-host",
 "level" : "Want",
 "otherVmIds" : ["08967fa9-2d1b-497d-bf27-cbf719f09954", "eff061db-6da7-41b4-82ad-9d6238884d56"]
}
```

