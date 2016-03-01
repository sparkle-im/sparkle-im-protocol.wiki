## Requesting a public key by its sha256sum
```
GET /v1/keys/{id}
```
The client requests public key for given hash.

1. `id` is sha256sum of the public key in hexadecimal string.

**Returns**

1. `404` unknown/unregistered public key.
2. `200` request succeeded. The structure below is returned.
```
{
    "key" : "{base64_encoded_public_key}"
}
```

## Registering new public key
```
POST /v1/keys/
{
    "key" : "{base64_encoded_public_key}"
}
```
The client upload new public key to server. Currently only RSA-4096 supported, use a CSPRNG for key generation.
Upload same public key multiple times will not change the result of request.

**Returns**

1. `400` badly formatted public key.
2. `200` request succeeded. The structure below is returned.
```
{
    "sha256sum" : "{hexadecimal_string_of_sha256sum}"
}
```