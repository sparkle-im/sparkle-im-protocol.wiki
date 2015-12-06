## Registering new push service
```
POST /v0/push/{receiver_id}
Authorization: Basic {signed_sha256sum}
{
  service_type: "{service_type}",
  registration_id: "{registration_id}",
  timestamp: "{timestamp}"
}
```
The client register new push service with server, one client should only have one registered push service, calling it again will overwrite old push service.
Currently `gcm` is the only accepted `service_type`, set `service_type` to null string will disable push notification, client should use polling to check for new messages.