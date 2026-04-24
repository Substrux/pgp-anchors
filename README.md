# Substrux PGP Trust Anchor

This repository is an independent anchor for the Substrux PGP signing
key. Every commit is produced on an air-gapped machine: the offline
master key certifies the action, and its signing subkey countersigns
the commit object. GitHub verifies the signature outside the
`substrux.io` infrastructure, so this channel does not share a failure
domain with the website, the Web Key Directory, or the published key
file.

The same fingerprint is published at:

  - the `/security` page on substrux.io
  - the Web Key Directory at
    https://substrux.io/.well-known/openpgpkey/hu/t5s8ztdbon8yzntexy6oz5y48etqsnbb
  - the public key served at https://substrux.io/security/substrux.asc

Verify the fingerprint on at least two channels before trusting the key
locally. If any channel disagrees with another, and no rotation has
been announced, treat the key as compromised and contact
`security@substrux.io` with the fingerprint seen, the channel, and the
UTC timestamp.

## Verification procedure

```
git clone https://github.com/Substrux/pgp-anchors
cd pgp-anchors
gpg --import public-key.asc
git log --show-signature HEAD
```

The `git log` output must contain:

```
gpg: Good signature from "Substrux Security <security@substrux.io>"
Primary key fingerprint: 2DAC EBF0 BB1B 3AB0 C0FB  D4EF 7F19 3AAC 41AA D691
     Subkey fingerprint: [current signing subkey — see git log output]
```

The `Primary key fingerprint` is the anchor — it must equal the
`FINGERPRINT` file in this repository exactly. The `Subkey fingerprint`
is the current signing subkey; it may differ between rotations.

A line reading `WARNING: This key is not certified with a trusted
signature` appears on first use. It clears once the key is locally
signed with `gpg --lsign-key`.

Cross-check the plaintext file:

```
cat FINGERPRINT
→ 2DACEBF0BB1B3AB0C0FBD4EF7F193AAC41AAD691
```

Verify artifact checksums:

```
sha256sum -c SHA256SUMS
gpg --verify SHA256SUMS.asc SHA256SUMS
```

`sha256sum -c` must end every filename with `OK`. `gpg --verify` must
include a `Good signature from "Substrux Security <security@substrux.io>"`
line and a `Primary key fingerprint` that matches the value above.

Open https://substrux.io/security in a browser and confirm the
fingerprint shown there matches the `FINGERPRINT` file byte-for-byte.

## What this repository is not

  - Not a place to report security issues. Use `security@substrux.io`
    with PGP encryption (import the key from this repository or via
    WKD).
  - Not a release channel for anything other than the fingerprint
    anchor.
  - Not writable by automated systems. Every commit is produced in a
    manual ceremony on an air-gapped machine.

## Privacy note

Cloning this repository reveals your IP address to GitHub. Use Tor, a
VPN, or a throwaway VM if that is relevant to your threat model.

## Cross-references

  - Substrux security policy: https://substrux.io/security
  - `security.txt` (RFC 9116): https://substrux.io/.well-known/security.txt
  - Channel list and rotation policy:
    https://github.com/Substrux/pgp-anchors/blob/main/CHANNELS.md
