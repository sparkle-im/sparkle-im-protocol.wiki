# TODO: use [Hashcash](https://en.wikipedia.org/wiki/Hashcash#Advantages_and_disadvantages) or other PoW system for anti-spam, sender info should be secret too! Specify message format for V1 protocol.
## Getting new messages
```
GET /v0/messages/{receiver_id}?since_id={since_id}&max_id={max_id}
```
Getting new messages from server, receiver_id is in hexadecimal string.

1. `receiver_id` is receiver's id in hexstring.
2. `since_id` (optional) returns results with an ID greater than `since_id`.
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
            "sender_id": {sender_id}
            "data": {encrypted_binary_message_blob_in_base64}
        },
        ...
    ]
}
```

## Sending new messages
```
POST /v0/messages/{receiver_id}
Authorization: Basic {signed_sha256sum}
{
    "sender_id": {sender_id},
    "messages" : [
        {encrypted_binary_message_blob_in_base64},
        ...
    ]
}
```
Send new messages to server, receiver_id is in hexadecimal string. Server will generate message id and attach current timestamp to message.

1. `receiver_id` is receiver's id in hexstring.

**Returns**

1. `404` unknown/unregistered clients.
2. `200` request succeeded.