# Post Payload

## Background

The encrypted message needs to be grouped to let Maskbook know which part is the signature or the iv. The payload format is used to split all the information in an encrypted message.

The version starts from -42 (negative 42). The 42 is from the _The Hitchhiker's Guide to the Galaxy_. The minus sign is considered as the _Alpha_ version.

## Current status
-38 is used to generate a new message.

-38~-40 is supported.

-41~-42 is no longer supported by Maskbook.

## Payload format

### Alpha -38

This version is introduced (October 9th, 2019) to resolve a problem that Maskbook is using an unstable hash function to hash the Crypto Key and cause the shared key is lost.

🎼4/4|`AESKeyEncrypted`|`iv`|`encryptedText`|`signature`|`authorPublicKey`|`publicShared`:||

`AESKeyEncrypted`: The encrypted AES key used to decrypt the message, encoded by base64. This key is only decryptable by the authors `LocalKey` (a local generated AES key) currently.

`iv`: A randomly generated binary data. Lenth = 16 * 8-bit unsigned integer, encoded by base64.

`encryptedText`: The encrypted text, encoded by base64.

`signature`: The signature signed by the author of the message, encoded by base64.

`authorPublicKey`: Author's public key. (Optional)

`publicShared`: An optional flag, if this flag is set, this post is publically shared to everyone using Maskbook. So the AES key of this post can be derived from the public message. **This mechanism is not used currently! This flag may be removed in the future**


### Alpha -39

This version is introduced(August 14th, 2019) to resolve a problem that Maskbook is leaking the receivers of a post.

🎼3/4|`ownersAESKeyEncrypted`|`iv`|`encryptedText`|`signature`:||

`ownersAESKeyEncrypted`: The encrypted AES key used to decrypt the message, encoded by base64. This key is only decryptable by the authors `LocalKey`.

`iv`: Same as version -38

`encryptedText`: Same as version -38

`signature`: Same as version -38


### Alpha -40

This version is introduced as the first formal version of Maskbook.

🎼2/4|`ownersAESKeyEncrypted`|`iv`|`encryptedText`|`signature`:||

`ownersAESKeyEncrypted`: Same as version -39

`iv`: Same as version -39

`encryptedText`: Same as version -39

`signature`: Same as version -39

### Alpha -41 and Alpha -42

This payload is used when Maskbook is in the internal test. Maskbook is no longer recognize these two versions anymore.

# Comment payload

🎶2/4|`encrypted_comment`:||

`encrypted_comment`: The encrypted comment content.