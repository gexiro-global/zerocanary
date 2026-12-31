# Security Policy & Coordinated Vulnerability Disclosure

ZeroCanary is engineered around client-side zero-knowledge cryptography (`AES-256-GCM`, `PBKDF2-HMAC-SHA-256` at `600,000` iterations, mutual `SCRAM-SHA-256` challenge-response authentication, `HMAC-SHA-256` attestations, and decentralized threshold `secp256k1` release verification on ICP Mainnet).

## Reporting a Vulnerability

If you discover a cryptographic, authentication, plausible-deniability oracle, SSRF, cross-origin, or edge-infrastructure vulnerability affecting `https://zerocanary.com` or canister `sctry-7qaaa-aaaam-qjsuq-cai`, **do not open a public GitHub issue**.

Report findings privately to:

- **Security & Legal Desk:** `security@gexiro.com` / `legal@gexiro.com`
- **Canonical Policy (RFC 9116):** [https://zerocanary.com/.well-known/security.txt](https://zerocanary.com/.well-known/security.txt)
- **GitHub Private Vulnerability Reporting:** Enabled on this repository (`Security -> Advisories -> Report a vulnerability`)

Please include:
1. Affected endpoint, URL parameter, canister method, or client-side cryptographic flow.
2. Deterministic, non-destructive reproduction steps.
3. Security impact assessment (confidentiality, integrity, time-lock bypass, plausible-deniability oracle, or availability).

## Verified Production Anchor & Scope

- **Active Edge Release:** `v1.5.0-modular-hardening` (`https://zerocanary.com`)
- **ICP Mainnet Notary Canister:** `sctry-7qaaa-aaaam-qjsuq-cai` (Live Wasm SHA-256: `c0e53fbada0013ba51bd682ea34a231aa30c6c63ccc1dca3c8ba8549993fdd25`, `@icp-sdk/core@^6.1.5` boundary, low-cycles upgrade/sweep/seal breakers, zero-clone `pre_upgrade`)
- **In Scope:** `https://zerocanary.com`, `/api/v1/*` modular 14-file continuity edge endpoints, cursor-persisted deadline sweep & bounded R2 garbage collector, Cloudflare Edge Rate Limiting (`ZC_RL_AUTH`, `ZC_RL_TELEMETRY`), signed single-use SCRAM-XOR challenge authentication on `GET /api/v1/owners/:hash/vaults` with atomic cross-isolate R2 nonce replay lock, header/POST token hygiene across `/offline-kit`, `/attachment`, and `/release` (`?token=` and `?ert=` query parameters rejected with `HTTP 400`), multi-file encrypted binary streaming (`/api/v1/vaults/:id/attachment`, up to `50 MB`), Envelope v3 three-role key-wrapping (including opt-in `offlineAirgapWrap`), SCRAM check-in verification, Duress plausible-deniability protections (`24h` coercion shield), the standalone Offline Recovery Kit (`.html`), and the Local Browser Search privacy boundary (`0` search queries sent over the network).
- **Out of Scope:** Volumetric denial-of-service (`DoS/DDoS`), social engineering, physical attacks, or automated destructive scanning against third-party payment processors (`Stripe`, `EVM RPCs`, `ICP Rosetta`).

## B2B Legal & Technical Trust Pack

Fiduciary counsel, law firms, and compliance reviewers can inspect our Technical and Organizational Measures (GDPR Art. 28/32 TOMs, EU sub-processors, Sec. 203 StGB context, and Non-Notarial / Non-QTSP scope boundaries):

- **English:** [https://zerocanary.com/legal/b2b-trust-pack](https://zerocanary.com/legal/b2b-trust-pack)
- **Deutsch (DACH):** [https://zerocanary.com/legal/kanzlei-vertrauenspaket](https://zerocanary.com/legal/kanzlei-vertrauenspaket)

We acknowledge valid reports promptly and remediate verified cryptographic or authorization issues with top priority.
