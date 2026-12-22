# ADR 0015: Canonical record serialization and hashing algorithm

## Status

Proposed

## Context

[data-model.md](../data-model.md#attestation-record-on-chain-soroban) defines
`AttestationRecord.record_hash` as `BytesN<32>` — a cryptographic hash of
"the emergency subset at attestation time" — and relies on responders' clients
re-hashing the fetched emergency subset and comparing it against the on-chain
value ([ADR 0002](0002-off-chain-data-on-chain-attestation.md)).

However, two independent implementations (`lafiya-web` in TypeScript and
`lafiya-contract` / verification tooling in Rust) cannot produce matching
digests unless both agree on:

1. **Canonical serialization** (tracked in Data Model issue #10): exact field
   inclusion, key ordering, character encoding, whitespace/Unicode
   normalization, and array/null handling.
2. **Hash function and output encoding** (tracked in Cryptography issue #32):
   which 256-bit hash function to use, why it fits Soroban's execution model,
   and how the 32-byte digest is encoded across TypeScript and Rust.

Without a single canonical specification, trivial differences — such as JSON
key order, trailing whitespace, `undefined` vs. `null`, or SHA-256 vs.
Keccak-256 — cause silent verification failures on the public emergency page.

## Decision

Compute `record_hash` as **SHA-256** over an **RFC 8785 (JCS) canonical UTF-8
JSON** serialization of the normalized [emergency
subset](../data-model.md#emergency-subset-public-qr-reachable).

### 1. Hash function and output encoding

- **Algorithm**: **SHA-256** (NIST FIPS 180-4).
  - **Soroban / Stellar ecosystem fit**: `soroban-sdk` exposes SHA-256 as a
    native host function (`env.crypto().sha256(&Bytes) -> BytesN<32>`), keeping
    on-chain verification/hashing metering minimal and matching
    `AttestationRecord.record_hash: BytesN<32>` directly.
  - **Security**: Provides 128-bit collision resistance and 256-bit preimage
    resistance, which is sufficient for tamper-evident commitment of public
    emergency records.
- **Output encoding**:
  - **On-chain / binary**: Raw 32-byte big-endian digest (`BytesN<32>` in
    Soroban Rust; `Uint8Array` of length 32 in TypeScript).
  - **API / display / test vectors**: Lowercase 64-character hexadecimal string
    (`[0-9a-f]{64}`), with no `0x` prefix.
- **Cross-language libraries**:
  - **TypeScript (`lafiya-web`)**: Standard Web Crypto API
    (`crypto.subtle.digest("SHA-256", bytes)`), Node.js `node:crypto`
    (`createHash("sha256")`), or `@noble/hashes/sha256`; JCS via `canonicalize`.
  - **Rust (`lafiya-contract` & off-chain tooling)**:
    `soroban_sdk::Env::crypto().sha256(&data)` on-chain or `sha2::Sha256`
    off-chain; JCS via `serde_json_canonicalizer` or `serde_jcs`.

### 2. Included and excluded fields

Only the 10 data fields of the [emergency
subset](../data-model.md#emergency-subset-public-qr-reachable) are hashed:

- Included: `age`, `allergies`, `blood_group`, `conditions`,
  `emergency_contacts`, `genotype`, `language`, `medications`, `name`,
  `photo_url`.
- Excluded: `attestation` (which holds the verification metadata itself) and
  all private full-profile fields (`date_of_birth`, `full_medical_history`,
  `facility_visits`, `contact_email`, `contact_phone`, `consent_flags`).

### 3. Pre-serialization normalization rules

Before serializing to canonical JSON, apply these rules deterministically:

1. **String normalization**: Normalize every string value using Unicode **NFC**,
   trim leading and trailing whitespace, and collapse internal runs of
   whitespace to a single ASCII space (`U+0020`).
2. **Optional / absent fields**: Serialize an absent `photo_url` as JSON
   `null` (never omit the key and never serialize `""`).
3. **Set-like string arrays** (`allergies`, `medications`, `conditions`):
   Normalize each element per rule 1, drop empty strings, deduplicate exact
   matches, and sort elements lexicographically by UTF-8 byte order.
4. **Ordered contact array** (`emergency_contacts`): Normalize each contact's
   `name`, `relationship`, and `phone` per rule 1, and preserve the
   patient-specified priority order (primary contact first).
5. **Integers**: Serialize `age` as a base-10 JSON integer with no leading
   zeros or fractional part.

### 4. Canonical byte serialization

Serialize the normalized object using **RFC 8785 (JSON Canonicalization
Scheme — JCS)** encoded as **UTF-8** without a byte-order mark (BOM) and
without a trailing newline:

- No whitespace between tokens (`:` and `,` have no surrounding spaces).
- Object keys sorted lexicographically by UTF-16 code units (for the ASCII
  keys above, this is `age`, `allergies`, `blood_group`, `conditions`,
  `emergency_contacts`, `genotype`, `language`, `medications`, `name`,
  `photo_url`; and for each `emergency_contacts` item: `name`, `phone`,
  `relationship`).

### 5. Worked test vector

Given a raw emergency-subset input (showing normalization of extra whitespace,
unsorted/duplicate `allergies`, and omitted `photo_url`):

```json
{
  "name": "  Musa   B.  ",
  "age": 34,
  "blood_group": "O+",
  "genotype": "AS",
  "allergies": ["Penicillin", "  Peanuts  ", "Penicillin"],
  "medications": ["Salbutamol inhaler"],
  "conditions": ["Asthma"],
  "emergency_contacts": [
    {
      "name": "Amina Bello",
      "relationship": "Spouse",
      "phone": "+2348012345678"
    }
  ],
  "language": "ha"
}
```

1. **Canonical UTF-8 JSON** (288 bytes, single line, no trailing newline):

```text
{"age":34,"allergies":["Peanuts","Penicillin"],"blood_group":"O+","conditions":["Asthma"],"emergency_contacts":[{"name":"Amina Bello","phone":"+2348012345678","relationship":"Spouse"}],"genotype":"AS","language":"ha","medications":["Salbutamol inhaler"],"name":"Musa B.","photo_url":null}
```

1. **Expected `record_hash`** (SHA-256, lowercase hex):

```text
c1644c607c3764f34c192190e52feb5359d665a8a547a59e0eac774efcb62341
```

## Consequences

- `lafiya-web` and `lafiya-contract` share a single, language-neutral
  canonicalization and hashing pipeline with a concrete test vector that
  cross-repo contract tests can assert against directly.
- Adding, renaming, or changing the type of any emergency-subset field is a
  breaking hash change for existing attestations and must follow the
  [data-model versioning policy](../data-model.md#versioning) and schema
  migration playbook.
- Sorting `allergies`, `medications`, and `conditions` makes the hash
  invariant to UI list ordering, while preserving `emergency_contacts` order
  means reordering primary vs. secondary contacts intentionally invalidates
  the prior attestation.
- Choosing RFC 8785 JSON over a custom binary layout trades a small amount of
  payload size (irrelevant off-chain, since only the 32-byte digest goes
  on-chain) for straightforward debugging and zero-dependency TypeScript
  compatibility.
