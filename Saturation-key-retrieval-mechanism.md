# Summary

Alice can retrieve her previous AES keys from her friends by announcing her new public key on her Facebook profile, if she loses her keystore.

# Background

Orthodoxly, each post should be encrypted with a session AES key which is never reused. This design might lead to some problems:

- It increases transmission and storage burden.
- It increases the risk of loss of access to previous posts upon losses of private keys and AES keys.

# Purpose

In order to minimize the damage of losses of private keys and AES keys, AES keys should be kept with saturation backup.

In order to expedite the process in which friends get latest AES keys, AES keys should be retrievable through supposedly everyone who has the desired AES key.

# Keeping

# Retrieval

# Authentication