# ZeroCanary Technical Architecture & Cryptographic Verification Specification

> **Document Scope:** Public architecture, cryptographic trust boundaries, threat-model invariants, and external verification parameters for **ZeroCanary** (`https://zerocanary.com`). Proprietary source code is intentionally omitted from this repository.

---

## 1. Zero-Knowledge Threat Model & Dual-Plane Separation

ZeroCanary separates **data confidentiality**, **encrypted persistence**, and **timed release authority** across independent boundaries:

| Plane | Responsible Component | Visibility Guarantee |
| :--- | :--- | :--- |
| **Client Device (Browser)** | User browser via native W3C WebCrypto API | Full readable directives, multi-file attachments (`<= 50 MB`), `Owner Main Password`, `Recipient Unlock Password`, and `Emergency Duress Password`. Unencrypted files and raw keys never leave device memory. |
| **EU Object Custody** | European Union R2 Bucket (`EU / eeur` jurisdiction) | Stores exclusively `AES-256-GCM` encrypted envelopes (`Envelope v3`), encrypted `PKZIP` attachments, `SCRAM` verifier salts/stored-keys, and SHA-256 hashed license metadata. Zero plaintext visibility. |
| **Threshold Notary** | Autonomous ICP Mainnet Canister (`sctry-7qaaa-aaaam-qjsuq-cai`, `@icp-sdk/core@^6.1.5`) | Records immutable `SHA-256` payload commitments, autonomous deadline sweep timestamps, pre-seal (`250B`), upgrade (`0.1T`), and sweep (`0.15T`) cycle-balance breakers, zero-clone `pre_upgrade` (`std::mem::take`), and threshold `secp256k1` ECDSA release attestations. |

---

## 2. Envelope v3 Key Hierarchy (Three-Role Separation)

Each sealed deposit binds a randomly generated 256-bit Data Encryption Key (`DEK`) across independent roles:

1. **Owner Main Role (`ownerWrap`):**
   - Derived client-side via `PBKDF2-HMAC-SHA-256` (`600,000` iterations) with unique per-deposit salt.
   - Governs live check-ins, signed single-use SCRAM-XOR owner vault listing (`GET /api/v1/owners/:hash/challenge` and `GET /api/v1/owners/:hash/vaults` with atomic cross-isolate R2 nonce replay lock), and encrypted two-way deposit updates (`PUT /api/v1/vaults/:id`) authenticated with mutual `RFC 5802 SCRAM-SHA-256` challenge-response proofs bound to action, payload digest, timestamp, and single-use nonces.
2. **Recipient Online Role (`onlineWrap` + Server Time-Lock Share `wrappedReleaseKeyB64`):**
   - Derived from the independent **Recipient Unlock Password** chosen by the owner.
   - Prevents premature decryption before countdown expiration (`T=0`) or authorized emergency counsel release (`#ert=` recovery fragment + `POST /api/v1/vaults/:id/release` / `X-ZC-Release-Token` header auth; query `?token=` and `?ert=` parameters are rejected with `HTTP 400`), so the server alone cannot decrypt any deposit without the recipient's passphrase.
3. **Opt-In Offline Air-Gap Recovery Role (`offlineAirgapWrap`):**
   - By default, recipient recovery kits remain server time-locked (`onlineWrap`) until disclosure. When the owner opts in (`#zc-airgap-recipient-kit`) at sealing time, `offlineAirgapWrap` is embedded inside the standalone `.html` Offline Recovery Kit so recipients holding the file and **Recipient Unlock Password** can decrypt directly under `file:///` without network connectivity.
4. **Decoy Cover Role (`duressSecret` / Decoy Envelope):**
   - Independent encrypted cover note wrapped under the **Emergency Duress Password**, completely decoupled from primary vault key material.

---

## 3. Coercion & Duress Shield Invariants (Zero-Oracle Parity)

Under physical, border, or legal coercion, entering the **Emergency Duress Password** enforces strict side-channel parity:

- **HTTP & UI Parity:** Returns `HTTP 200` with structurally identical `HEARTBEAT_VERIFIED` confirmation and displays only the plausible Cover Note (including a matching decoy `.html` recovery export).
- **24-Hour Public Shield:** Silently places the primary vault under a `24-hour` public `423 Locked` protection shield against automated countdown disclosure while preserving internal vault integrity.
- **Canister Side-Channel Elimination:** Public canister health and telemetry queries normalize timing/count semantics so external observers cannot distinguish active check-in vs. duress freeze states by inspecting public canister metrics.
- **Out-of-Band Counsel Trigger:** Dispatches an optional `HTTPS` webhook payload to pre-designated legal counsel containing an emergency recovery link (`#ert=` fragment + `POST /api/v1/vaults/:id/release` / `X-ZC-Release-Token` header auth, never query-string tokens), authenticated with `X-ZeroCanary-Timestamp` and `X-ZeroCanary-Signature` (`HMAC-SHA-256`) under strict SSRF validation (`HTTPS`-only, private/loopback/CGNAT/cloud-metadata ranges rejected, redirects disabled).

---

## 4. Local Browser Search Privacy Contract (`Ctrl/Cmd + K`)

ZeroCanary's quick navigator (`Ctrl/Cmd + K` or `/`) runs **without** any external search API, remote inference, or query logging:

- The static index (`public/assets/zc-navigator-index.json`, `28` docs, `13` intents, `20` localized routes) is fetched once on first interaction into browser memory.
- Query tokenization, BM25 ranking across `EN`, `DE`, `ES`, `FR`, and `PL`, and deterministic workflow intent rules execute completely locally in your browser.
- Search strings entered by users generate **zero** outbound `fetch`, `XHR`, or `sendBeacon` requests (`0` bytes transmitted per search).

---

## 5. Independent Mainnet Verification Parameters

Auditors can verify the live ICP Mainnet notary canister state independently against Internet Computer public consensus:

| Parameter | Verified Production Value |
| :--- | :--- |
| **Canister Principal** | `sctry-7qaaa-aaaam-qjsuq-cai` |
| **Master Governance Anchor** | `3339665` |
| **Live Wasm Module SHA-256** | `c0e53fbada0013ba51bd682ea34a231aa30c6c63ccc1dca3c8ba8549993fdd25` |
| **Threshold ECDSA Public Key (`secp256k1`)** | `036e0032b752069dee0dbc076a4c4705e336199880678d0602340e56f304f1f96d` |
| **Edge Runtime Version** | `v1.5.0-modular-hardening` |
| **Object Custody Jurisdiction** | European Union (`EU / eeur`) |

---

## 6. Standalone `.html` Offline Recovery Kit Format & Edge Hardening

Every sealed deposit produces a self-contained `.html` file operating cleanly under `file:///` with zero external CDN scripts:

- **Built-in 5-Language UI:** Localized recovery workflow (`EN`, `DE`, `ES`, `FR`, `PL`) with zero network calls required for deposits `<= 20 MB` when decrypted via owner password or opt-in `offlineAirgapWrap`.
- **Hybrid Large-Archive Support (`20-50 MB`):** Larger binary archives stream encrypted chunks exclusively after release authorization via header/POST credentials (`Authorization: Bearer`, `X-ZC-Release-Token`, `POST /api/v1/vaults/:id/release`) and decrypt locally inside your browser via W3C WebCrypto `AES-256-GCM`.
- **Edge, Canister & Modular Hardening (`v1.5.0-modular-hardening`):**
  - Acyclic 14-module Edge Worker DAG powered by `@icp-sdk/core@^6.1.5` (replacing legacy `@dfinity/*` `3.4.3`), zero empty or silent catch blocks, and `22/22` automated JS/Edge tests alongside `9/9` Rust canister unit tests.
  - Cursor-persisted deadline sweep (`ops/cron-sweep-state.json` eliminating >35-action cursor starvation with wrap-around pass) paired with bounded R2 garbage collection (`ops/cron-gc-state.json`) removing expired `>7d` Sandbox blobs, `>72h` pending ICP/USDC intents, and `>1h` expired owner nonces while sparing paid deposits and immutable `SHA-256` proofs.
  - ICP Mainnet canister `pre_upgrade` zero-clone state move (`std::mem::take`) with low-cycles breakers for `upgrade` (`0.1T`) and `sweep_expired_vaults` (`0.15T`), plus pre-seal `MIN_SEAL_CYCLES_THRESHOLD` (`250B` cycles).
  - Cloudflare Edge Rate Limiting bindings (`ZC_RL_AUTH`, `ZC_RL_TELEMETRY`) paired with signed single-use SCRAM-XOR challenge auth on `GET /api/v1/owners/:hash/vaults` (atomic R2 `If-None-Match: *` nonce replay lock).
  - Strict query-token rejection across `/offline-kit`, `/attachment`, and `/release` (`HTTP 400` on `?token=` or `?ert=`), replaced by `POST /api/v1/vaults/:id/offline-kit`, `#ert=` recovery fragments, and `X-ZC-Release-Token` headers.
  - Payment verification (`Stripe`, `USDC` EVM RPCs, `ICP` Rosetta) with pre-image order intents (`secretCommitmentSha256`), block timestamp freshness checks, atomic cross-isolate locks, Stripe dispute webhook parity (`charge.dispute.created`, `charge.dispute.closed`, `charge.dispute.funds_withdrawn`), `256 KB` webhook payload limits, and `10s` upstream fetch timeouts.
  - Published B2B Legal & Technical Trust Pack documentation ([`/legal/b2b-trust-pack`](https://zerocanary.com/legal/b2b-trust-pack) EN, [`/legal/kanzlei-vertrauenspaket`](https://zerocanary.com/legal/kanzlei-vertrauenspaket) DE) covering GDPR Art. 28/32 TOMs, EU sub-processors, and explicit Non-Notarial / Non-QTSP scope.

---

**Operator:** Gexiro Global Enterprises Ltd (Gibraltar) · [https://zerocanary.com](https://zerocanary.com) · [SECURITY.md](SECURITY.md)
