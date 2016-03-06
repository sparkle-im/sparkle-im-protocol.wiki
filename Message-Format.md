## Message Encryption Process
1. Sender should generate 256-bit random key `K(AES)` and 128-bit random `IV`(block size for AES is 128-bit). Use of high entropy random source and CSPRNG is highly recommended.
2. Encrypt Message `M` with 256-bit AES in CBC mode and PKCS5 padding. Cipher text `CM = AESEncrypt(K(AES), IV, M)`.
3. Compute SHA256 checksum for CM and Sender's public key. `HASH = SHA256(CM), SID = SHA256(SenderPublic)`.
4. Concatenate SID with domain of server which sender registered on e.g. `SID`@server.com, then encrypt it `CS = AESEncrypt(K(AES), IV, SID@server.com)`
4. Sender sign `HASH` with it's own RSA private key. `SIG = RSAEncrypt(SenderPrivate, HASH)`
5. Sender encrypt `K(AES)` with receiver's RSA public key. `EK = RSAEncrypt(ReceiverPublic, K(AES))`
6. Send `CM`, `CS`, `EK`, `IV`, `SIG`.

## Message Decryption Process
1. Receiver decrypt `EK` with it's private key. `K(AES) = RSADecrypt(ReceiverPrivate, EK)` to get `K(AES)`
2. Decrypt CS to get `SID` and sender's server.
3. Receiver use `SID` in request to get sender's public key from sender's server, if fail, go to step 4.
4. Compute hash `HASH = SHA256(CM), DSIG = RSADecrypt(SenderPublic, SIG)`, compare `DSIG`, `HASH`, if checksums match, mark message as verified.
5. Decrypt message: `M = AESDecrypt(K(AES), IV, CM)`. User should be informed if message is not verified.