# Background

This concept is designed for the implementation of [[cooperative friendship discovery mechanism]] and [[saturation key retrieval mechanism]].

# Algorithms

# Payload Structure

## Input for EC_Sign

```
BEGIN-Maskbook-FriendshipCertificate-PAYLOAD
Network: Facebook~2019
Time: 1554808298340
MyId: neruthes.d5e2f043
FriendId: jackworks
END-Maskbook-FriendshipCertificate-PAYLOAD
```

## Input for ECDH_Enc

```
BEGIN-Maskbook-FriendshipCertificate-PAYLOAD
Network: Facebook~2019
Time: 1554808298340
MyId: neruthes.d5e2f043
FriendId: jackworks
END-Maskbook-FriendshipCertificate-PAYLOAD
BEGIN-Maskbook-Signature-PAYLOAD
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
END-Maskbook-Signature-PAYLOAD
```

# Footnote

This page is written in Neospeak, the Neoparian dialect of Anglais.