## Requesting a public key by its sha256sum
```
GET /v0/keys/:id
```
The client requests public key for given hash.

1. `id` is sha256sum of the public key in hexadecimal string.

**Returns**

1. `200` request succeeded, with base64 encoded responding public key in response body.
2. `400` badly formatted sha256sum.
3. `404` unknown/unregistered public key.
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

1. `200` request succeeded, with hexadecimal string of sha256sum for public key uploaded in response body.
2. `400` badly formatted public key.
3. `409` uploaded public key already exist on this server.
```
{
    "sha256sum" : "{hexadecimal_string_of_sha256sum}"
}
```
## Registering new shared secret
```
POST /v0/secrets/
```
The client upload new shared secret to server, it should be encrypted by receiver's public key.
 
**Returns**

1. `200` request succeeded.
2. `400` badly formatted request.