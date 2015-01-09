v7 of cf-riak-cs-release was released on January 8th, 2015. 

### Highlights

- Improved garbage collection
- Compilation fixed to be compatible with BOSH version 2743 and newer (older versions of this release cannot be deployed with BOSH version 2743)
- Riak upgraded to 1.4.10, Riak CS and Stanchion upgraded to 1.5.0
- Auto-sized resource pools (VMs created for errands on-demand)
- Ruby updated to 2.1.5 on broker
- ssl_validation for acceptance tests now  defaults to false

### Manifest Changes

- No manifest properties added or removed