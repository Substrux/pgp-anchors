# Trust Channels

The Substrux signing key is published through four channels. Verify
the fingerprint on at least two before trusting the key locally.

| # | Channel                 | URL / Command                                                                                   | Verification authority    |
|---|-------------------------|-------------------------------------------------------------------------------------------------|---------------------------|
| 1 | Website (canonical)     | https://substrux.io/security                                                                    | substrux.io HTTPS         |
| 2 | Public key file         | https://substrux.io/security/substrux.asc                                                       | substrux.io HTTPS         |
| 3 | Web Key Directory (WKD) | https://substrux.io/.well-known/openpgpkey/hu/t5s8ztdbon8yzntexy6oz5y48etqsnbb                  | substrux.io HTTPS         |
| 4 | This repository         | `git log --show-signature` on https://github.com/Substrux/pgp-anchors                            | GitHub (independent)      |

Channels 1–3 share the `substrux.io` HTTPS origin and therefore share
a failure domain. Channel 4 is deliberately on independent
infrastructure — GitHub validates the commit signature outside the
Substrux control plane, so a compromise of the website origin does not
propagate to this channel.

## Fingerprint

```
2DACEBF0BB1B3AB0C0FBD4EF7F193AAC41AAD691
```

Split into 4-character groups for reading aloud:

```
2DAC EBF0 BB1B 3AB0 C0FB  D4EF 7F19 3AAC 41AA D691
```

## Key hierarchy

  - **Master key** — Ed25519, capability `[C]` (certify only), stored
    offline. Never signs commits directly.
  - **Signing subkey** — Ed25519, capability `[S]`, certified by the
    master key. Produces every commit signature in this repository.
    Rotated on its own cadence without rotating the master key.

The `Primary key fingerprint` shown by `git log --show-signature` is
the master fingerprint — this is what you match against the
`FINGERPRINT` file. The `Subkey fingerprint` on the following line is
the current signing subkey; it changes at each subkey rotation and is
not used as the trust anchor.

## Rotation

  - **Signing subkey** rotates on expiry (annual cadence). A new
    commit is produced in this repository, certified by the same
    master key, explicitly listing the retiring subkey.
  - **Master key** rotates only on suspected compromise or as its
    expiry approaches. A new commit is produced, signed by the
    previous master key, explicitly revoking the old fingerprint and
    announcing the replacement. The remaining channels (`/security`,
    the public key file, WKD) are updated in lockstep.

Any change to this repository that is not accompanied by an
announcement on https://substrux.io/security must be treated as a
compromise indicator.
