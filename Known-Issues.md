- Credentials returned by the broker include a uri which cannot be curled.

  ```
    "credentials": {
      "access_key_id": "access-key",
      "secret_access_key": "secret-key",
      "uri": "http://access-key:secret-key@p-riakcs.domain.com/service-instance-some_guid"
    },
  ```

  S3 authentication does not support basic auth; do not expect curl to work with this uri. Clients should parse the hostname and bucket from the `uri` string, and use `access_key_id` and `secret_access_key` for authentication. For instructions on using command line clients, see our documentation [Clients](https://github.com/cloudfoundry/cf-riak-cs-release/blob/master/docs/clients.md).

- For final releases v6 and earlier, acceptance tests (both manual and via BOSH errand) will fail unless the default org quota allows provisioning of at least one service instance.

- Final releases v6 and earlier cannot be deployed with BOSH director version 2743 or newer