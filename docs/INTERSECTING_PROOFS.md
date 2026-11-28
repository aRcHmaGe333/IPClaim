# IPClaim — intersecting public and private proofs

**Proposal by Slavko Stojnić · 2026-11-28 · Optional extension**

A person should be able to establish evidence of work without having to publish the work itself. Another person who independently develops the same thing should be able to discover an overlap later and correct their claim without either person having to turn it into a dispute.

Use two separate records: a confidential repository holding the work and a public repository holding evidence that a particular version of that work was committed to at a particular time. Make the evidence itself the subject of further cryptographic evidence. The two histories intersect through commitments to each other's signed receipts, not just through hyperlinks.

## Intersecting proof sequence

The following is a proposed interoperable construction, not a deployed or audited implementation. Use established cryptographic primitives. One possible profile is SHA-512, Ed25519 signatures, RFC 8785 canonical JSON for manifests, and RFC 3161 timestamp tokens. Each artifact is immutable once sealed.

1. **Private seal A.** In the private repository preserve exact original file bytes, a manifest of file paths, sizes and SHA-512 digests, a unique claim ID, claimant key identifier, and a secret 256-bit cryptographically random nonce. For selective disclosure, use independently salted Merkle leaves instead of a single manifest commitment. Sign the canonical private manifest with the claimant's private key. Request an independent timestamp over a digest of the entire signed envelope, including its signature. Preserve the timestamp response, certificate chain and verification material. Seal A is the complete signed envelope and timestamp evidence.
2. **Public seal B.** Publish a signed public statement with the claim ID, claimant public key (or stable fingerprint and retrievable key), scope safe for public disclosure, digest of the exact bytes of seal A and the preceding public receipt digest, if any. The public statement need not contain the confidential manifest, nonce, file names, repository address or original work. Timestamp the signed public statement independently and publish the signed statement and timestamp token together. Seal B therefore commits to the cryptographic evidence of A, not merely to the work. Preserve its immutable public commit identifier as a locator.
3. **Private return seal C.** In the private repository create a new signed receipt binding the exact digest of seal A, the exact digest of the complete public seal B (including its signature and timestamp token), the immutable public commit locator, and the preceding private receipt digest. Timestamp this signed return receipt. The private history now commits to the public cryptographic evidence that already commits to the private evidence.
4. **Public closing seal D.** Publish and timestamp a new signed public receipt binding the digests of complete seals B and C and the same claim ID. This closes the outward evidence loop without publishing C's contents. Subsequent versions continue from the preceding sealed receipts on each side. Every timestamp applies to already-created bytes, so no digest depends on itself or on a future digest.

```text
Private repository                     Public repository
A  signed original + TSA seal
   |---------------- H(A) ------------> B  signed public commitment + TSA seal
C  signed return receipt + TSA seal <---| H(B)
   |---------------- H(C) ------------> D  signed closing receipt + TSA seal
```

For B and D, the public repository's existing IPClaim Git-tree RFC 3161 workflow can additionally anchor the Git tree containing the complete receipts. That workflow is separate from timestamping the signed receipt bytes; do not substitute a Git commit date for an independent timestamp. A public timestamp proves that the commitment existed by that time. Only a verified opening proves that the particular disclosed material matches it.

## Cryptographic encoding and independent verification

Use a versioned, domain-separated signed envelope with explicit record type, claim ID, key identifier, sequence number and parent receipt digests. Encode the payload using RFC 8785; sign the UTF-8 canonical payload bytes with Ed25519 and encode the signature in base64url without padding. Define the signed envelope as canonical JSON containing the payload and signature. Submit SHA-512 of those exact envelope bytes as the RFC 3161 message imprint. Define each complete seal as canonical JSON containing that signed envelope and the exact DER timestamp response encoded in base64url without padding. Hash the exact UTF-8 canonical seal bytes with SHA-512 when referencing a seal. Use lowercase hexadecimal digest strings of fixed length. Identify the algorithms and protocol version in every signed payload. Keep timestamps and signatures as original bytes, not reconstructed textual representations.

The original private file manifest commits to bytes rather than filenames alone. Reject ambiguous paths and duplicate entries. Use fresh secret randomness per claim (or per leaf); do not publish it until opening. For independently disclosable elements, use a versioned Merkle scheme with domain-separated leaf and interior hashes and unambiguous encoding; publish the root, preserve the leaf salts and inclusion paths, and disclose only relevant leaves and paths. This variant needs a separately specified and tested tree encoding before implementation.

A verifier receives the relevant original bytes or authorized Merkle openings, seals A–D, certificates, keys and public locators. Recompute commitments, check signatures and key association, validate each timestamp imprint and trust chain, check claim IDs and sequence links, and compare the public records against independently retained copies. A changed original, timestamp token, signature or referenced receipt breaks a downstream commitment. Keep redundant copies and optionally anchor the public receipts with a second independent TSA or independently witnessed append-only log. Two repositories controlled by the same person are not two independent authorities. Timestamp and signature renewal, key rotation and archival validation material are necessary for long-term use.

The result is evidence of existence, integrity, sequence and signing-key control, subject to the security of the algorithms, keys and timestamp authorities. It is tamper-evident rather than absolutely impossible to forge. It does not by itself prove invention, identity, legal title, novelty, entitlement to a patent or wrongdoing by a later claimant.

## Good-faith overlap and correction

IPClaim's default exclusion of already-owned, already-claimed or already-disclosed work remains in force. A previously private record may be impossible for another person to discover before making a claim. That fact is not evidence of dishonesty.

When overlap is discovered:

- The earlier claimant presents the relevant private evidence and intersecting receipts to the other party, or to a mutually trusted independent verifier under confidentiality where necessary.
- Both parties verify the receipts, compare the actual contribution and its chronology, and distinguish overlapping material from independently original additions and pre-existing rights. Evidence can be exchanged in both directions.
- Where the evidence establishes that part of a claim should not have been made, the claimant can acknowledge the evidence and narrow or withdraw that part without conceding misconduct. Record the correction as a new linked, dated statement; preserve the original evidence and history.
- Where the evidence establishes only earlier existence, or rights remain uncertain, leave the overlap explicitly unresolved rather than treating chronology as automatic ownership. Use, licensing and legal rights remain separate questions. Applicable law, independent creation and existing rights are respected.

The purpose is to make correction ordinary, inexpensive and welcome. A person who had no way of knowing about an earlier private contribution should be able to correct an honest claim without blame or unnecessary proceedings. The same principle applies to the author of the earlier record if older evidence is subsequently found. Participation is voluntary; a timestamp cannot compel another party to surrender legal rights.

## Existing techniques and scope

Linked timestamps, signatures, commitments, cross-certification and transparency logs are established techniques. This proposal applies them to IPClaim's public/private evidence and good-faith correction model. It does not claim those established cryptographic methods as original.

References: [Haber and Stornetta, How to Time-Stamp a Digital Document (1991)](https://doi.org/cwwxd4); [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161); [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785); [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032); [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162); [cross-certification example, US20020112157](https://patents.google.com/patent/US20020112157); [IPClaim verification](../VERIFY.md).

This optional protocol can be implemented and evaluated independently of any particular hosting service. The existing IPClaim license and default exclusion apply only to the original contribution, subject to applicable law.
