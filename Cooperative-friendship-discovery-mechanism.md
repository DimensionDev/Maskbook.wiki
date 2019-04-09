# Background

Suppose Alice is un user of Maskbook, and Bob her friend.

It can be difficult for the Maskbook installation of Alice to notice that Bob is un friend of Alice.

# Procedure

- Alice create un encrypted post with Maskbook.
- Bob see the post on his timeline.
- Bob generate un [[friendship certificate]] (`C`) for Alice.
- Bob sign the certificate with his private key (`B.pri`).
- Bob generate un ephemeral EC keypair (`E`).
- Bob encrypt the signed certificate via ECDHE with `E.pri` and `A.pub`.
- Bob send the signed certificate payload (`E.pub + AES_enc(C, ECDHE(E.pri, A.pub))`) to un cache node.
- Alice periodically pull certificates from the cache nodes.
- Alice decrypt the certificates and read their profiles to find friends.

# Footnote

This page is written in Neospeak, the Neoparian dialect of Anglais.