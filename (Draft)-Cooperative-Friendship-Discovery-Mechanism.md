Warning: This mechanism is not implemented yet and it is a draft.

# Background

Suppose Alice is a user of Maskbook, and Bob her friend.

It can be difficult for the Maskbook installation of Alice to notice that Bob is a friend of Alice.

# Procedure

- Alice creates an encrypted post with Maskbook.
- Bob sees the post on their timeline.
- Bob generates a [[UserGroup Membership Certificate]] (`Cert`) for Alice.
- Bob signs the certificate with their private key (`B.pri`).
- Bob generates a temporary EC keypair (`E`).
- Bob encrypts the signed certificate via ECDH with `E.pri` and `A.pub`.
- Bob sends the signed certificate payload (`E.pub + ECDH_Enc(Cert, E.pri, A.pub)`) to a cache node.
- Alice periodically pulls certificates from the cache nodes.
- Alice decrypts the certificates and reads their profiles to find friends.

# Cache Node Data Storage

## Channels

Upon generating the certificate, Maskbook client will calculate the SHA512 of the username of the recipient, and get the trailing `N` bits as Virtual Address Identifier (VAID).

N is a server-determined integer, with valid range of 4-23. VAID length greater than 8 will be unlocked since 2020-09-15; VAID length greater than 16 will be unlocked since 2022-04-01.

Alice, as the receiver, will calculate her own VAID, and periodically retrieve all certificates, which are sent to that VAID, from cache nodes. Alice shall try decrypting every certificate payload.

# Friends List Visibility Preference

In this process, we want to guarantee that no third party would ever gain any knowledge about the existence of friendship between Alice and Bob, in due respect to their rights to set and update their friends list visibility preferences.

As the receiver, Alice will not reveal any information.

As the sender, Bob risks revealing information to third parties. To prevent such intelligence leak, Bob must take caution. In this case, Bob will allow third parties notice that Alice is receiving a friendship certificate, but third parties will not be able to figure out who exactly the sender is. This might be enough, for now.