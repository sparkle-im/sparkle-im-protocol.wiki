TODO:
Use RSA-SHA256 for integrity check, use RSA-AES256CBC for encryption. This should eliminate constant shared secret.

1. Sender should generate 256-bit random key `K(AES)` and 128-bit random `IV`(block size for AES is 128-bit). Use of high entropy random source and CSPRNG is highly recommended.
2. Sender encrypt Message `M` with 256-bit AES in CBC mode and PKCS5 padding. Cipher text `CM = AESEncrypt(K(AES), IV, M)`.
3. Sender compute SHA256 checksum for CM. `HASH = SHA256(CM)`.
4. Sender sign `HASH` with it's own RSA private key. `SIG = RSAEncrypt(SenderPrivate, HASH)`
5. Sender encrypt `K(AES)` and `IV` and `SIG` with receiver's RSA public key. `EK = RSAEncrypt(ReceiverPublic, K(AES)), EIV = RSAEncrypt(ReceiverPublic, IV), ESIG = RSAEncrypt(ReceiverPublic, SIG)`.
