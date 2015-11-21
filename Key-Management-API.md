## Requesting a public key by its sha256sum
```
GET /v0/keys/{id}
```
The client requests public key for given hash.

1. `id` is sha256sum of the public key in hexadecimal string.

**Returns**

1. `400` badly formatted sha256sum.
2. `404` unknown/unregistered public key.
3. `200` request succeeded. The structure below is returned.
```
{
    "key" : "{base64_encoded_public_key}"
}
```

## Registering new public key
```
POST /v0/keys/
{
    "key" : "{base64_encoded_public_key}"
}
```
The client upload new public key to server. Currently only RSA-4096 supported, use a CSPRNG for key generation.

**Returns**

1. `400` badly formatted public key.
2. `409` uploaded public key already exist on this server.
3. `200` request succeeded. The structure below is returned.
```
{
    "sha256sum" : "{hexadecimal_string_of_sha256sum}"
}
```
## Registering new shared secret
```
POST /v0/secrets/{sender_id}
Authorization: Basic {signed_sha256sum}
{
    secrets: [
        {
           receiver_id: {receiver_id},
           secret: {secret_encrypted_with_receiver_public_key}
        },
        ...
    ]
    timestamp: {current_unix_time}
}
```
The client upload new shared secret to server, it should be encrypted by receiver's public key.
 
**Returns**

1. `200` request succeeded.
1. `401` invalid authentication credentials.
1. `415` badly formatted JSON.