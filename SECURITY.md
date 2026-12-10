# Security policy

This integration sits between a home and the internet, so security reports get priority.

## Supported versions

Only the latest release receives fixes. Update through HACS and restart Home Assistant. Pairing
survives an update.

## Reporting a vulnerability

Do not open a public issue. Report privately, either way:

- GitHub: **Security, Report a vulnerability** on
  [nirholas/three-ws-home-assistant](https://github.com/nirholas/three-ws-home-assistant/security/advisories/new).
- Email: [security@three.ws](mailto:security@three.ws). The full disclosure policy is at
  [three.ws/trust](https://three.ws/trust#disclosure).

Include the integration version (Settings, Devices and services, three.ws), your Home Assistant
version and install type, and the steps to reproduce.

## Scope

In scope: anything that lets three.ws, the relay, or anyone on the network path do more inside a
home than the allowlist in `custom_components/three_ws/allowlist.json` permits, leaks the local
credential this integration creates, or accepts a pairing it should refuse.

What a compromised relay can and cannot do by design is written down in the
[threat model](https://github.com/nirholas/three.ws/blob/main/docs/home-relay-threat-model.md).
Behaviour that matches it is not a vulnerability, but a gap between the document and the code is.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Python) | Python's `ssl` module uses the OpenSSL it was built against. | X25519MLKEM768 needs OpenSSL 3.5 or later: Debian trixie (the current `python:*-slim` base) or Alpine 3.22+. Bookworm-based images ship OpenSSL 3.0 and cannot negotiate it. |
| Keys and signatures | A scan with three.ws `pq-scan` finds no key exchange, signature or wallet key code in this repository. | Nothing to migrate beyond the transport above. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
