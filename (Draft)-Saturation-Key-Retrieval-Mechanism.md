Warning: This mechanism is not implemented yet and it is a draft.

# Summary

Alice can retrieve her previous AES keys from her friends by announcing her new public key on her Facebook profile, if she loses her keystore. So that Alice can always decrypt her own posts even if she loses everything but her Facebook account, as long as at least one of her friends uses Maskbook without a simultaneous loss of keystore.

This may extend to support her friends who would like to retrieve her previous AES keys from her friends, by presenting a valid friendship certificate from Alice.

# Background

Orthodoxly, every post should be encrypted with an AES key which is never reused for another post. In comparison to reusing AES keys, following the cryptographic dogma might lead to some problems:

- It increases transmission burden and storage burden.
- It increases the risk of loss of access to previous posts upon losses of private keys and AES keys.

These problems aside, this mechanism is designed to maximize the extent to which the ephemerality of AES keys is allowed.

# Purpose

In order to minimize the damage of losses of private keys and AES keys, AES keys should be kept with saturation backup.

In order to expedite the process in which friends get latest AES keys, AES keys should be retrievable through supposedly everyone who has the desired AES key.

# Keeping

# Retrieval

# Authentication