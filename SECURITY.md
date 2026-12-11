# Security Policy

## Production Status and Post-Quantum Migration

Classical elliptic-curve primitives (ECC/BLS) in Chinwag are being replaced in response to the [NSA advisory on transitioning to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). Do not deploy Chinwag in production until the post-quantum migration is complete.

## Reporting a Vulnerability

Please report security vulnerabilities privately to **security@emunlabs.com** or via [emunlabs.com/contact](https://emunlabs.com/contact). Please do not open public GitHub issues or pull requests for security vulnerabilities.

To encrypt your report, use our canonical OpenPGP key:

- User ID: Emun Labs, Inc. <security@emunlabs.com>
- Fingerprint: `18F7 4765 1163 EC04 617B 0000 190A D562 6CDB 92A9`
- Public key: [security-emunlabs-pubkey.asc](https://github.com/emunlabs/.github/blob/main/security-emunlabs-pubkey.asc)

## Scope

Applies to repositories under the github.com/emunlabs organization and Emun Labs, Inc.-operated endpoints.

## Response Time

We aim to acknowledge reports within 48 hours. Please include a description of the issue, affected component, reproduction steps, and suggested mitigation, and allow reasonable time for a verified fix before public disclosure.
