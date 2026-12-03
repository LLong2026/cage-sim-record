# Seat DID documents

Public DID documents for the three Conclave seats of SQUIRL OS.

Each seat has a `did:web` identifier served as JSON:

- `seats/c1/did.json` and `seats/c1/enrolment.json`
- `seats/c2/did.json` and `seats/c2/enrolment.json`
- `seats/c3/did.json` and `seats/c3/enrolment.json`

Each document carries the seat's ML-DSA-87 public key (FIPS 204), its SHA-256 fingerprint, a
watermark, and the digest of the enrolment record it belongs to. The enrolment view alongside it
lists the witness signatures each seat has collected. No private key, contact address or personal
detail appears in this repository, by design.

A seat key is only accepted if its public key hashes to the fingerprint on the live seat grant.
Anything else is refused, including a real registered key belonging to a different seat.

SQUIRL OS Technologies LLC
