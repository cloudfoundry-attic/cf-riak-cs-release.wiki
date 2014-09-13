v6 of cf-riak-cs-release was released on September 9th, 2014. 

### Highlights

- Seeded bucket names at deploy time
- Configurable transport protocol for syslog forwarding (UDP, TCP, RELP)
- The service can be deployed to AWS

### Manifest Changes

- No manifest properties added or removed

### Known Issues

- Garbage collection is not yet functional. When objects are deleted, they are no longer listed for bucket contents, but they are not deleted from disk. This can lead to persistent disk filling up. Until this issue is resolved, operators should increase the persistent disk allocated to Riak CS nodes.