For Japanese version written by community: [Maskbook-Mitome](https://mitome.in/sns/maskbook.html)

## How to report a bug?

Follow **this link** to report a bug: [Report Bug](https://maskbook.com/links/?report-bug).

However, if you have any problem with cryptocurrency-related features (e.g. Ethereum Red Packet 🧧), please read [FAQ: Cryptocurrency Features](https://github.com/DimensionDev/Maskbook/wiki/FAQ:-Cryptocurrency-Features) instead.

## Why does Maskbook recommend users to publish their public keys in their bio?

Maskbook will generate a keypair for each user. The keypair type (for nerds: "ECDH+ECDSA over SECP256K1") we use is compatible with Bitcoin, Ethereum, OpenPGP, and other major asymmetric cryptography applications. The public key generated is your unique identifier (and is a valid representation of an Ethereum wallet). Placing your public key in your bio is highly recommended but not required. You can still publish encrypted posts and claim Ethereum Red Packets without publishing your public key, but others may not send you encrypted post or cryptocurrency directly, since they cannot know who is the recipient unless they know your public key.

## How does a recipient read an encrypted post?

As a selected recipient of an encrypted post, the recipient may be able to decrypt the post when seeing a webpage which contains the post. The decryption is automatic. Maskbook will automatically show the decrypted content and replace the ciphertext in the webpage, when the recipient scrolls sees the post.

## Why is there a strange link in my tweet?

This is called "Magic URL" in our glossary. You **do not need to click** it. 

Twitter has a length limit for tweets but the limit can be bypassed. For a link which is as long as 400 characters, since Twitter compresses the link into a "t.co" short link, the length of the short link (instead of the original link) is considered in terms of length limit of tweets. By conjuring a Magic URL, we are able to contain sufficient information in one tweet. But well, you should still avoid writing too many words in one post.

## Compatibility Problem with Vimium?

You may disable "Advanced Security Mode" in Settings. Enabling it may lead to compatibility problems with browser extensions like Vimium.