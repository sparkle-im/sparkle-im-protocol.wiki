## Message Encryption Process
1. Sender should generate 256-bit random key `K(AES)` and 128-bit random `IV`(block size for AES is 128-bit). Use of high entropy random source and CSPRNG is highly recommended.
2. Encrypt Message `M` with 256-bit AES in CBC mode and PKCS5 padding. Cipher text `CM = AESEncrypt(K(AES), IV, M)`.
3. Compute SHA256 checksum for CM and Sender's public key. `HASH = SHA256(CM), SID = SHA256(SenderPublic)`.
4. Sender sign `HASH` with it's own RSA private key. `SIG = RSAEncrypt(SenderPrivate, HASH)`
5. Sender encrypt `K(AES)`, `SID`, `IV` and `SIG` with receiver's RSA public key. `EK = RSAEncrypt(ReceiverPublic, K(AES)), EIV = RSAEncrypt(ReceiverPublic, IV), ESIG = RSAEncrypt(ReceiverPublic, SIG), ESID = RSAEncrypt(ReceiverPublic, SID)`.
6. Send `CM`, `EK`, `EIV`, `ESIG`, `ESID`.

## Message Decryption Process
1. Receiver decrypt `EK`, `EIV`, `ESIG`, `ESID` with it's private key. `K(AES) = RSADecrypt(ReceiverPrivate, EK),... etc.` to get `K(AES)`, `SID`, `IV` and `SIG`.
2. Receiver use `SID` in request to get sender's public key from server, if fail, go to step 4.
3. Compute hash `HASH = SHA256(CM), DSIG = RSADecrypt(SenderPublic, SIG)`, compare `DSIG`, `HASH`, if checksums match, mark message as verified.
4. Decrypt message: `M = AESDecrypt(K(AES), IV, CM)`. User should be informed if message is not verified.