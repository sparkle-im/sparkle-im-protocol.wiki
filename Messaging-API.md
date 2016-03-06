## Getting new messages
```
GET /v1/messages/{receiver_id}?since={since}&count={count}
```
Getting new messages from server, receiver_id is in hexadecimal string.

1. `receiver_id` is receiver's id in hexstring.
2. `since` (optional) returns results with an ID >= `since`.
3. `count` (optional) returns n results, while n less then or equal `count`.

**Returns**

1. `404` unknown/unregistered clients.
2. `200` request succeeded. The structure below is returned.
```
{
    "messages" : [
        {
            "id": {message_id},
            "timestamp": {message_timestamp},
            "message": {encrypted_binary_message_blob_in_base64}
        },
        ...
    ]
}
```

## Sending new messages
```
POST /v1/messages/{receiver_id}
{
    "messages" : [
        {encrypted_binary_message_blob_in_base64},
        ...
    ]
}
```
Send new messages to server, `receiver_id` is in hexadecimal string. Server will generate message id and attach current timestamp to message.

**Returns**

1. `404` unknown/unregistered clients.
2. `400` badly formatted message.
2. `200` request succeeded.