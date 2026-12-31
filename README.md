<p align="center">
  <a href="https://zerocanary.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg" />
      <img src="assets/logo-light.svg" alt="ZeroCanary Logo" width="280" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://zerocanary.com">
    <img src="assets/banner-obsidian.svg" alt="ZeroCanary: Private Digital Continuity Vault and Automatic Check-In Timer" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://zerocanary.com"><img src="https://img.shields.io/badge/Platform-zerocanary.com-0C0A08?style=for-the-badge&logo=shield&logoColor=D99B26&labelColor=151310&color=1D1A16" alt="zerocanary.com"></a>
  <a href="https://zerocanary.com/for-law-firms"><img src="https://img.shields.io/badge/B2B-Law_Firms_%26_Counsel-0C0A08?style=for-the-badge&logo=scale&logoColor=D99B26&labelColor=151310&color=1D1A16" alt="For Law Firms"></a>
  <a href="https://zerocanary.com/legal/b2b-trust-pack"><img src="https://img.shields.io/badge/Trust_Pack-GDPR_TOMs_%26_Scope-0C0A08?style=for-the-badge&logo=lock&logoColor=D99B26&labelColor=151310&color=1D1A16" alt="B2B Trust Pack"></a>
  <a href="https://zerocanary.com/press"><img src="https://img.shields.io/badge/Press_%26_Media-Brand_Kit-0C0A08?style=for-the-badge&logo=readthedocs&logoColor=D99B26&labelColor=151310&color=1D1A16" alt="Press & Media"></a>
  <a href="https://www.linkedin.com/showcase/zerocanary/"><img src="https://img.shields.io/badge/LinkedIn-ZeroCanary-0C0A08?style=for-the-badge&logo=linkedin&logoColor=D99B26&labelColor=151310&color=1D1A16" alt="LinkedIn"></a>
  <a href="https://x.com/zerocanary_com"><img src="https://img.shields.io/badge/X-@zerocanary__com-0C0A08?style=for-the-badge&logo=x&logoColor=D99B26&labelColor=151310&color=1D1A16" alt="X @zerocanary_com"></a>
  <a href="https://bsky.app/profile/zerocanary.com"><img src="https://img.shields.io/badge/Bluesky-@zerocanary.com-0C0A08?style=for-the-badge&logo=bluesky&logoColor=D99B26&labelColor=151310&color=1D1A16" alt="Bluesky @zerocanary.com"></a>
  <a href="https://social.zerocanary.com/@zerocanary"><img src="https://img.shields.io/badge/Fediverse-@zerocanary@zerocanary.com-0C0A08?style=for-the-badge&logo=mastodon&logoColor=D99B26&labelColor=151310&color=1D1A16" alt="Fediverse"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v1.5.0--modular--hardening-D99B26?style=flat-square&labelColor=151310" alt="Release v1.5.0-modular-hardening">
  <img src="https://img.shields.io/badge/Languages-EN_%C2%B7_DE_%C2%B7_ES_%C2%B7_FR_%C2%B7_PL_(90_Sitemap_URLs)-38BDF8?style=flat-square&labelColor=151310" alt="5 Languages 90 Sitemap URLs">
  <img src="https://img.shields.io/badge/Encryption-AES--256--GCM_(WebCrypto)-10B981?style=flat-square&labelColor=151310" alt="AES-256-GCM">
  <img src="https://img.shields.io/badge/KDF-PBKDF2--SHA256_(600k)-0284C7?style=flat-square&labelColor=151310" alt="PBKDF2 600k">
  <img src="https://img.shields.io/badge/Auth-SCRAM--SHA256_%2B_Threshold_secp256k1-EAB854?style=flat-square&labelColor=151310" alt="SCRAM + Threshold secp256k1">
  <img src="https://img.shields.io/badge/Search-Local_Browser_Search-A855F7?style=flat-square&labelColor=151310" alt="Local Browser Search">
  <img src="https://img.shields.io/badge/Telemetry-Zero--Cookie_%C2%B7_Zero--IP-F59E0B?style=flat-square&labelColor=151310" alt="Zero-Cookie Zero-IP Telemetry">
  <img src="https://img.shields.io/badge/Recovery-Offline_.html-D97706?style=flat-square&labelColor=151310" alt="Offline HTML Recovery">
</p>

---

# ZeroCanary

## What ZeroCanary Does

**ZeroCanary is a private digital vault with an automatic check-in timer.** You lock important instructions, recovery credentials, and sensitive documents (`.pdf`, `.zip`, `.7z`, `.key`, `.jpg`, `.docx`, up to `50 MB`) directly inside your own browser before anything is uploaded.

If something unexpected happens and you stop confirming your presence on schedule, ZeroCanary releases the sealed deposit to your chosen recipient along with a standalone **Offline Recovery File (`.html`)** that opens in any web browser without an internet connection, user account, or tracking cookies.

> **Repository Scope (Public Specification & Brand Identity Only):** This public repository hosts architectural specifications, cryptographic verification references, coordinated vulnerability disclosure rules ([SECURITY.md](SECURITY.md)), and brand assets. Production application source code and infrastructure remain private (`0` source code files hosted here).

---

## Visual Continuity Flow

<p align="center">
  <img src="assets/architecture-flow.svg" alt="ZeroCanary Dual-Plane Zero-Knowledge Continuity Architecture" width="100%" />
</p>

---

## Core Cryptographic & Dual-Plane Continuity Architecture

| Capability | Technical Implementation | Operational Guarantee |
| :--- | :--- | :--- |
| **Client-Side Sealing (`<= 50 MB` Multi-File)** | Native W3C WebCrypto (`AES-256-GCM`, `PBKDF2-HMAC-SHA-256` at `600,000` iterations, `HKDF-SHA-256`) + in-browser multi-file `PKZIP` bundling | Unencrypted files, notes, and passphrases never leave your device (`0 bytes sent` in sandbox and continuity score evaluations). |
| **Dual-Plane EU Custody & Threshold Notary** | European Union encrypted storage (`EU eeur`) paired with ICP Mainnet Threshold Notary canister (`sctry-7qaaa-aaaam-qjsuq-cai`, `@icp-sdk/core@^6.1.5`) enforcing `MIN_SEAL_CYCLES_THRESHOLD` (`250B` cycles), low-cycles upgrade/sweep breakers (`0.1T` / `0.15T`), and zero-clone `pre_upgrade` (`std::mem::take`) | Zero readable visibility at the storage layer paired with lossless canister upgrades, immutable `SHA-256` commitments, and threshold `secp256k1` release attestations. |
| **Envelope v3 Three-Role Key Separation** | Independent DEK key-wrapping across Owner Main, Recipient Online (`onlineWrap` + `wrappedReleaseKeyB64` time-lock share), and opt-in Air-Gap Recipient (`offlineAirgapWrap` via `#zc-airgap-recipient-kit`) roles | Default kits remain time-locked until server release; opt-in air-gap kits allow immediate offline decryption by recipients holding the **Recipient Unlock Password** without ever exposing the **Owner Main Password** or **Emergency Duress Password**. |
| **Replay-Resistant Auth & Two-Way Check-Ins** | Mutual challenge-response `SCRAM-SHA-256` check-ins plus signed single-use SCRAM-XOR challenge auth on `GET /api/v1/owners/:hash/vaults` with atomic cross-isolate R2 nonce replay lock | Owners verify availability (`24h` to `365d`), list deposits, and update instructions or attachments without single-use proof replay across Cloudflare Worker isolates. |
| **Coercion & Duress Shield (Plausible Deniability)** | Constant `HTTP 200` `HEARTBEAT_VERIFIED` duress flow + decoy cover note + decoy offline kit + `24h` public `423 Locked` shield + constant-size canister telemetry | Under physical pressure, an observer sees a normal check-in and cover note while designated counsel receives an HMAC-signed webhook with `#ert=` recovery fragment and `X-ZC-Release-Token` header auth (query `?token=` / `?ert=` rejected with `HTTP 400`). |
| **Modular Edge Runtime & Cursor-Persisted GC** | Acyclic 14-module Edge Worker DAG (`22/22` automated JS/Edge tests + `9/9` Rust canister tests, `0` silent catches), cursor-persisted deadline sweep (`ops/cron-sweep-state.json`), and bounded R2 garbage collector (`ops/cron-gc-state.json`) | Eliminates 35-action cron cursor starvation and purges expired `>7d` Sandbox blobs, `>72h` pending ICP/USDC intents, and `>1h` expired owner nonces while sparing paid tiers and immutable `SHA-256` proofs. |
| **Local Browser Search (`Ctrl/Cmd+K`)** | Static index + 5-language BM25 and 13-rule intent matcher executing completely locally inside browser RAM | Instant search across guides, tools, and settings with **`0` network queries** and zero search-history leakage. |
| **Standalone Offline Recovery Kit (`.html`)** | Downloaded via `POST /api/v1/vaults/:id/offline-kit` (`0` query tokens in URLs); self-contained HTML + W3C WebCrypto decryptor with 5-language UI (`EN`, `DE`, `ES`, `FR`, `PL`) | Embeds deposits up to `20 MB` directly inside `.html` for `file:///` offline opening and streams larger `20-50 MB` packages via header-authenticated `POST` / `X-ZC-Release-Token` after authorization. |
| **Zero-Cookie Telemetry, Rate Limits & Webhook Parity** | Aggregated funnel metrics (`0` cookies, `0` R2 IP storage) with bot/datacenter traffic filtering, Cloudflare Edge Rate Limiting (`ZC_RL_AUTH`, `ZC_RL_TELEMETRY`), `256 KB` webhook guard, and Stripe dispute webhook parity | Privacy-first operational metrics without fingerprinting, protected by edge rate limits and automatic revocation on `charge.refunded` and `charge.dispute.*` events. |

---

## Public Cryptographic Verification

External auditors and fiduciaries can independently verify ZeroCanary's live Mainnet threshold notary boundary using the public values below (full protocol in [ARCHITECTURE.md](ARCHITECTURE.md)):

| Verification Anchor | Live Public Value |
| :--- | :--- |
| **ICP Mainnet Canister ID** | `sctry-7qaaa-aaaam-qjsuq-cai` |
| **Master Governance Anchor** | `3339665` |
| **Live Canister Wasm SHA-256** | `c0e53fbada0013ba51bd682ea34a231aa30c6c63ccc1dca3c8ba8549993fdd25` |
| **Threshold ECDSA Public Key (`secp256k1`, compressed)** | `036e0032b752069dee0dbc076a4c4705e336199880678d0602340e56f304f1f96d` |
| **Active Edge Production Release** | `v1.5.0-modular-hardening` |
| **Public SHA-256 Proof Verifier** | [https://zerocanary.com/tools/sha256-notary](https://zerocanary.com/tools/sha256-notary) |

---

## One-Time Continuity Passes & Settlement

ZeroCanary operates globally across **5 languages (`EN`, `DE`, `ES`, `FR`, `PL`)** on anonymous bearer Continuity Passes (`ZC-...`) with zero personal accounts or recurring subscriptions, backed by a **14-day unused pass refund guarantee** and standalone `.html` offline recovery.

| Tier | Cadence & Scope | Multi-Currency Settlement (`USD · EUR · PLN · USDC · ICP`) |
| :--- | :--- | :--- |
| **Evaluation Sandbox** | `$0` · `1-hour` test timer · live browser encryption, three-role passwords & offline kit verification | Instant access (`No card required`) |
| **ZeroCanary Solo Pass (`SOLO`)** | `$39` (`~$3.25/mo`) · `€36` (`~€3/mo`) · `159 PLN` (`~13 PLN/mo`) (`12m` one-time) · `1` active deposit · `24h-365d` timers · `<= 50 MB` files + `30-day` grace | **Active:** Stripe (`Card`, `Apple/Google Pay`, `SEPA EUR`, `BLIK/P24 PLN`) + **On-Chain `USDC`** (`Base`, `Arbitrum`, `Ethereum`) |
| **Private Sovereign Pass (`SOVEREIGN`)** | `$49 / €45 / 199 PLN` (`3m`) · `$89 / €82 / 359 PLN` (`6m`) · `$149 / €139 / 599 PLN` (`12m`) · up to `10` active deposits · `24h-365d` timers · `<= 50 MB` archives + `30-day` grace | **Active:** Stripe (`Card`, `Apple/Google Pay`, `SEPA EUR`, `BLIK/P24 PLN`) + **On-Chain `USDC`** + **`ICP Ledger`** |
| **Law Firm & Family Office (`COUNSEL`)** | `$490` · `€450` · `1,990 PLN` (`12m`) · **unlimited** active client deposits · `<= 50 MB` archives · HMAC webhook automation, B2B VAT invoice & **14-Day Law Firm Pilot** | **Active:** Stripe Institutional B2B VAT Checkout + **On-Chain `USDC`** + **`ICP Ledger`** · Pilot via [`/for-law-firms`](https://zerocanary.com/for-law-firms) |
| **On-Chain Settlement** | Direct ERC-20 **`USDC`** (`Base`, `Arbitrum`, `Ethereum`) and native **`ICP Ledger`** settlement with pre-image intent protection & instant bearer pass issuance | **Active:** Automated On-Chain Receipt & Intent Proof Claim |

---

## Documentation & Discovery Endpoints

- **Technical Architecture & Verification Guide:** [ARCHITECTURE.md](ARCHITECTURE.md)
- **Coordinated Vulnerability Disclosure Policy:** [SECURITY.md](SECURITY.md) · [`/.well-known/security.txt`](https://zerocanary.com/.well-known/security.txt)
- **B2B Legal & Technical Trust Pack:** [`/legal/b2b-trust-pack`](https://zerocanary.com/legal/b2b-trust-pack) (EN) · [Deutsch: `/legal/kanzlei-vertrauenspaket`](https://zerocanary.com/legal/kanzlei-vertrauenspaket) (DE) (GDPR Art. 28/32 TOMs, EU sub-processors, Sec. 203 StGB context, explicit Non-Notarial / Non-QTSP scope)
- **Live Vault Console (`EN | DE | ES | FR | PL`):** [https://zerocanary.com](https://zerocanary.com)
- **Law Firms & Fiduciary Counsel:** [`/for-law-firms`](https://zerocanary.com/for-law-firms) ([EN 1-Pager PDF](https://zerocanary.com/assets/docs/ZeroCanary-Counsel-Brief-EN.pdf)) · [Deutsch: `/fuer-kanzleien`](https://zerocanary.com/fuer-kanzleien) ([DACH 1-Pager PDF](https://zerocanary.com/assets/docs/ZeroCanary-Kanzlei-Leitfaden-DACH.pdf))
- **Architecture Comparisons:** [https://zerocanary.com/compare](https://zerocanary.com/compare)
- **Press & Brand Kit (`v1.5.0`):** [https://zerocanary.com/press](https://zerocanary.com/press) (WebP social assets `?v=6` + EU AI Act Art. 50(2) editorial media disclosure)
- **Continuity Tools (`SHA-256 Notary` & `Continuity Score`):** [`/tools`](https://zerocanary.com/tools)
- **Technical Briefings:** [https://zerocanary.com/briefings](https://zerocanary.com/briefings)
- **Discovery Metadata:** [sitemap.xml (`90` URLs)](https://zerocanary.com/sitemap.xml) · [llms.txt](https://zerocanary.com/llms.txt) · [llms-full.txt](https://zerocanary.com/llms-full.txt) · [humans.txt](https://zerocanary.com/humans.txt) · [feed.xml](https://zerocanary.com/feed.xml)
- **Official Channels:** [LinkedIn Showcase](https://www.linkedin.com/showcase/zerocanary/) · [X `@zerocanary_com`](https://x.com/zerocanary_com) · [Bluesky `@zerocanary.com`](https://bsky.app/profile/zerocanary.com) · [Fediverse `@zerocanary@zerocanary.com`](https://social.zerocanary.com/@zerocanary) · [Nostr NIP-05 `_@zerocanary.com`](https://zerocanary.com/.well-known/nostr.json)

---

## Legal & Governance

Operated by **[Gexiro Global Enterprises Ltd](https://gexiro.com)** (Gibraltar). European Union encrypted custody paired with decentralized ICP Mainnet threshold timestamp notarization. ZeroCanary provides technical cryptographic custody tooling and is not a notary public, statutory trust service, or Qualified Trust Service Provider (QTSP) under eIDAS.

The public specification documentation in this repository is licensed under [Creative Commons Attribution 4.0 International (CC-BY-4.0)](LICENSE). Production source code for `zerocanary.com` and brand/trademark assets under `assets/` are not covered by this license.

© Gexiro Global Enterprises Ltd. All rights reserved.
