- Credentials returned by the broker include a uri which cannot be curled.

  ```
    "credentials": {
      "access_key_id": "access-key",
      "secret_access_key": "secret-key",
      "uri": "http://access-key:secret-key@p-riakcs.domain.com/service-instance-some_guid"
    },
  ```

  This is due to the S3 API authentication method not supporting basic auth. Do not expect curl to work with this uri. Clients must currently parse the hostname and bucket from the `uri` string. For instructions on using command line clients, see our documentation [Client](https://github.com/cloudfoundry/cf-riak-cs-release/blob/master/docs/clients.md)

- Garbage collection is not yet functional. When objects are deleted, they are no longer listed for bucket contents, but they are not deleted from disk. This can lead to persistent disk filling up. Until this issue is resolved, operators should increase the persistent disk allocated to Riak CS nodes.