## Registering new push service
```
POST /v0/push/{id}
Authorization: Basic {signed_sha256sum}
{
  service_type: "{service_type}",
  registration_id: "{registration_id}",
  timestamp: "{timestamp}"
}
```
The client register new push service with server, one client should only have one registered push service, calling it again will overwrite old push service.
Currently `gcm` is the only accepted `service_type`, set `service_type` to empty string `""` will disable push notification, client should use polling to check for new messages.

1. `id` is sha256sum of the public key in hexadecimal string.
2. `service_type` is the push service provider.
3. `registration_id` is the id client registered with given push service provider.
4. `timestamp` is current unix time on client machine.

**Returns**

1. `404` unknown/unregistered public key.
2. `200` request succeeded. 
