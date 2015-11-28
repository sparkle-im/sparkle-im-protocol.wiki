## Getting new messages
```
GET /v0/messages/{sender_id}/{receiver_id}
```
Getting new messages from server, both id is in hexadecimal string.

**Returns**

1. `404` unknown/unregistered clients.
2. `200` request succeeded. The structure below is returned.
```
{
    "messages" : [
        {
            "id": {message_id},
            "timestamp": {message_timestamp},
            "sender_id": {sender_id},
            "receiver_id": {receiver_id},
            "sha256sum": {sha256sum_of_blob},
            "signature": {sha256sum_signed_by_sender},
            "data": {encrypted_binary_message_blob_in_base64}
        },
        ...
    ]
}
```