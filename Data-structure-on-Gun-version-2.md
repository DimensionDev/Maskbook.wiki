# Why Maskbook designs the data structure this way?

```ts
type PersonOnGun = { proofPostId: string }
type SharedAESKey = { encryptedKey: string; salt: string }
interface PostOnGun {
    [cutNBitsFromFront_hash_ReceiversPublicKey: string]: SharedAESKey[]
}
export interface ApplicationStateInGunVersion2 {
    [sha512_base64_PersonIdentifier_OR_sha512_base64_PostSalt: string]: PersonOnGun | PostOnGun
}
```

## Design goals

### Not enumerable

The attacker can not enumerate all related nodes from the database.

### Anti-cracking

The attacker can not find out real-world information from the database.

e.g. `base64(content)` is bad because it can be decoded and restore the content easily.

### Anti-censor

The attacker can not check if a piece of information is encoded and encrypted in the database.

e.g. md5(content) is bad because if Sauron already knows the content, he can check if `md5(content)` is in the database.

### Friendly calculation cost

User's computer can not afford too many crypto calculations. We need to limit the calculation cost in a reasonable size.

### Anti-Denial of service

The attacker can not make our service down.

The attacker can do these things:

-   Remove/overwrite valid data
-   Push too many useless data

## How we store people's data

```ts
{
    [key: hash(PersonIdentifier)]: NormalJSONData
}
```

### Pros and cons

-   [x] Not enumerable
    -   Only available when this node is the root node.
-   [x] Anti-cracking
    -   OK, after the hash, it is not quite possible to restore the original PersonIdentifier
-   [ ] Anti-censor
    -   No. Because the only information required for a normal user who wants to query data is the PersonIdentifier.
    -   And the PersonIdentifier is public data. So it must be verifiable by the PersonIdentifier.
    -   If you except key distribution under a danger environment, this is not a good way to do.
-   [x] Friendly calculation cost
    -   OK, hash once, get the key.
-   [ ] Anti-Denial of service
    -   No. Not possible if we allow users to change another public/private key pair.
    -   As a remedy, every time a user verify others public key, they will publish it again on the gun.
    -   But it can not prevent continuously pollution.

## How we store posts' keys

```ts
{
    [key: networkHint + cutNBitsFromFront(N, hash(salt))]: {
        [key: cutNBitsFromFront(N2, hash(ReceiversPublicKey))]: SharedAESKey[]
    }
}
```

> NetworkHint is used to reduce the computational works.
>
> For Facebook, it is "" (historical reason).
> For Twitter, it is "twitter-".
> For any other network that doesn't have lots of users, use "anonymous-"

### Pros and cons

-   [x] Not enumerable
    -   Only available only this node is the root node.
-   [x] Anti-cracking
    -   OK, after the hash, it is not quite possible to restore the original salt
-   [x] Anti-censor
    -   OK. We cut the hash, so hash "biphonixphgcip" and hash "biphonixhicprdoiyp" share the same prefix "biphonix", if the client doesn't hold the right key, they can not distinguish if the data in this "biphonix" node belongs to "biphonixphgcip" or "biphonixhicprdoiyp".
-   [x] Friendly calculation cost
    -   OK. `N` must not be too small and the second layer (hash of the ReceiversPublicKey) is used to reduce the calculation cost.
-   [ ] Anti-Denial of service
    -   [x] Prevent delete / overwrite data can be done with custom gun middleware
    -   [ ] Prevent trash data is not possible. Serve can not verify what is useful and what isn't

## How to choose the `hash` function, the `N` and `N2` in the above process?

To be done.
