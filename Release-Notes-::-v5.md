v5 of cf-riak-cs-release was released on August 22nd, 2014. 

### Highlights

- Default stemcell is now Trusty go_agent 2682
- Python package added for Trusty support
- Ruby package added for Trusty support
- Added Riak backup script
- Added sample stubs for vSphere and AWS
- Restructured templates
- Improved ./update script to work with a branch

### Manifest Changes

- No manifest properties added or removed

### Known Issues

- Garbage collection is not yet functional. When objects are deleted, they are no longer listed for bucket contents, but they are not deleted from disk. This can lead to persistent disk filling up. Until this issue is resolved, operators should increase the persistent disk allocated to Riak CS nodes.