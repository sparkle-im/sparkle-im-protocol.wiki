TODO: Redesign a simplified API with Curve25519
===============================================


For detailed REST API, check [Key Management API](https://github.com/sparkle-im/sparkle-im-protocol/wiki/Key-Management-API), [Messaging API](https://github.com/sparkle-im/sparkle-im-protocol/wiki/Messaging-API) and [Push Service Registration API](https://github.com/sparkle-im/sparkle-im-protocol/wiki/Push-Service-Registration-API)

Typical workflow for a client.

Registration
============

1. Generate key pair and upload public key to Sparkle server.
2. Registering client with push service provider, and upload registration ID to Sparkle server.

Key Exchange
============

1. Clients exchange public keys' sha256sum over trusted channel, e.g. exchange by QR Code over a video conference.
2. Clients download desired public keys using corresponding sha256sum.
3. Clients generate and upload shared secrets encrypted by the public key of intended receiver.
4. Server send push notification to intended receiver to inform it of new shared secrets. (Optional)
5. Clients download shared secrets and decrypt them with private key.

Message Exchange
===============

1. Sender upload message encrypted with the shared secret with intended receiver.
2. Server send push notification to intended receiver. (Optional)
3. Receiver download message from server and decrypt it with shared secret.