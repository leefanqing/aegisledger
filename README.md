# AegisLedger — On-Chain Verifiable Evidence & Deterministic DeFi Valuation Protocol

> **Built for Gnome Tavern Hackathon on Gno.land (`onyx-1`)**  
> **Live Realm Portal**: `https://onyx.testnets.gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger`  
> **Reusable Pure Package**: `https://onyx.testnets.gno.land/p/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/evidence`  
> **Zero-Backend Live Web Explorer**: `https://leefanqing.github.io/aegisledger/`

---

## What AegisLedger Solves

Prediction/evidence verification and DeFi protocol valuation live in separate silos: an agent that verifies a public milestone or security event cannot transparently update an on-chain valuation, and a DeFi valuation model cannot cryptographically prove which sources justified its numbers.

**AegisLedger** bridges both natively on **Gno.land** with zero floating-point arithmetic, zero off-chain databases, and full on-chain auditability:

1. **Composable Pure Package (`p/.../evidence`)**: Any third-party Gno.land DeFi, oracle, or prediction-market realm can import our stateless package for:
   - **Length-Prefixed Canonical Sealing (`SHA-256`)** preventing delimiter-collision ambiguity (`key=len:value`) and rejecting 1-byte tampering.
   - **O(log N) Incremental RFC 6962 §2.1 Merkle Commitments** (`rfc6962-v1:<leaf_count>:<root_hex>`) with `0x00`/`0x01` domain separation and largest-power-of-two splitting (eliminating tail-duplication ambiguity and O(N²) append costs).
   - **Deterministic Zero-Float 8-Factor DeFi Valuation Engine** (`0..10000` integer basis points, overflow-safe mathematical floor `MulDivBps` up to `$1T USD`, baseline replay immune to clamping drift).
   - **Strict RFC-3629 UTF-8, RFC-3339 UTC, and WHATWG URL §3.5 IPv4/DNS validation**.
2. **Stateful Verification & Valuation Realm (`r/.../aegisledger`)**:
   - **Separated Permissionless Submission vs. Accredited Independent Review**: Anyone may submit sealed evidence (`1–8` sources via lossless `aegis-sources-v1|` framing) or onboard community-declared DeFi protocols. Binding consensus (`VERIFIED` / `REJECTED` / `DISPUTED`) requires **2 independent accredited reviewers** distinct from the submitter; original supporters are strictly barred from disputing the same claim.
   - **Two-Step Safe Governance (`ProposeAdmin` → `AcceptAdmin`)**: Pull-over-push admin handover with strict bech32 validation (`addr.IsValid()`) and distinct `ReviewerAdded` / `ReviewerUpdated` / `ReviewerRemoved` chain events.
   - **Unbounded Lifetime History + Bounded Operational Gas**: Separates immutable `AllHistory` from bounded `PendingQueue` (50/protocol, 5/author, permissionless expiry after 2,000 blocks) and `ActiveSignals` (100/protocol with finalized-window archival into `FinalizedTGEBps`).
   - **Frozen Signal Weights & Exact Baseline Rollback**: Freezes a submitter's reputation-derived signal weight at verification height so later cross-protocol reputation changes never drift historical valuations; successful disputes within 1,000 blocks exclude the overturned claim and replay all other remaining valid signals cleanly.
   - **O(pageSize) Indexed Reads, Slot-Sanitized Gnoweb Portal & Non-Payable Guard**: Secondary AVL indexes (`protocolsByFDV`, `verifiersByRep`, per-protocol `ValuationHistory`), clamped pagination, `p/nt/markdown/sanitize/v0` on every lexical slot, and `cur.Previous().IsUserCall() && len(unsafe.OriginSend()) > 0` rejecting accidental attached GNOT.
3. **Zero-Backend Live Companion Explorer (`web/index.html`)**:
   - Queries `https://rpc.onyx.testnets.gno.land/abci_query` (`vm/qeval`) directly from the browser (`Access-Control-Allow-Origin: *`), featuring strict Live vs. Genesis telemetry, interactive 8-factor valuation inspection, and an **Interactive 1-Byte Tamper Lab** running both browser WebCrypto SHA-256 and live Onyx VM `VerifyExternalPackageWithSources`.

---

## Architecture

```mermaid
flowchart LR
  Sub["Community Submitter / Agent"] -->|"SubmitEvidence / WithSources (1-8)"| Realm["r/.../aegisledger (Stateful Realm)"]
  Rev["Accredited Reviewers (Quorum=2, Disjoint Dispute=2)"] -->|"AttestEvidence / ChallengeVerified"| Realm
  Realm -->|"Import pure logic"| Pkg["p/.../evidence (Stateless Package)"]
  Pkg -->|"SHA-256 + RFC 6962 O(log N) Frontier"| Realm
  Pkg -->|"Zero-Float 8-Factor Replay Engine"| Realm
  Realm -->|"Render(path) + sanitize/v0"| Gnoweb["Gnoweb Portal (onyx.testnets.gno.land)"]
  Realm -->|"vm/qeval JSON + VerifyExternalPackage"| Web["Zero-Backend Web Explorer (web/index.html)"]
```

---

## Live Onyx Testnet Deployment (`onyx-1`)

- **Chain ID**: `onyx-1` (`https://rpc.onyx.testnets.gno.land:443`)
- **Deployer / Initial Admin**: `g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je`
- **Audited 19-File Source Fingerprint (Ordinal LF SHA-256)**: `02c23b3b6204850bbb9a536c8b33f4b66adce887e77800a24c0e54f7d6779bc2`
- **Live RFC 6962 §2.1 Merkle Commitment**: `rfc6962-v1:4:14c23182f3b345842d7c106c533c7d78a4246bc9affa0a8af0613037584486b9`
- **Live Gnoweb Links (all HTTP 200)**:
  - Package: `https://onyx.testnets.gno.land/p/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/evidence`
  - Realm Home: `https://onyx.testnets.gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger`
  - Protocols Board: `https://onyx.testnets.gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger:protocols`
  - Evidence Ledger: `https://onyx.testnets.gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger:evidences`
  - Verifiers & Committee: `https://onyx.testnets.gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger:verifiers`
  - Verify & CLI Guide: `https://onyx.testnets.gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger:verify`

### Verified Live Multi-Signer Lifecycle Transactions (`onyx-1`)

Every core state transition was executed live on `onyx-1` across **6 distinct testnet wallets** (`deployer`, community submitter `sub-1`, and 4 independent accredited reviewers `rev-1..4`):

| Lifecycle Stage | Action & Signer | Block | Tx Hash | Verified On-Chain Outcome |
|---|---|---|---|---|
| **1. Deploy Pure Package** | `addpkg` `p/.../evidence` (`deployer`) | `1562172` | `JUknueoWJGEn1UcJ1HDgAnwzE1wmlk+HFXjigY2dY/g=` | Immutable stateless sealing, RFC 6962 & 8-factor math |
| **2. Deploy Stateful Realm** | `addpkg` `r/.../aegisledger` (`deployer`) | `1562184` | `QgRpu3i2awfwI/ObFlo7Z/aZTYJ5KVyeSOp4RwRYVGg=` | 4 genesis benchmarks + `ev-000001` fixture live |
| **3. Activate Committee** | `AddReviewer` ×4 (`deployer` → `rev-1..4`) | `1562303–1562308` | `+03F313EZ…`, `cKteS291…`, `+ovgjMI/b…`, `lZRh8v+w…` | `CommitteeStatus() = ACTIVE:5`, `IsCommitteeReady() = true` |
| **4. Permissionless Onboarding** | `RegisterProtocol("lombard-lbtc")` (`sub-1`) | `1562316` | `6zdP2I+fZpuR0I4s2B84SOrGhCXzmF0i+JyYpRyBfOM=` | Composite `86.62%`, initial implied FDV `$341,679,280` |
| **5. Multi-Source Seal & Verify** | `SubmitEvidenceWithSources` (`sub-1`, 3 URLs) + 2× `AttestEvidence` (`rev-1`, `rev-2`) | `1562354`, `1562359`, `1562361` | `pcxDmdog…`, `GZIWrzdR…`, `9B4bRd1u…` | `ev-000002` `VERIFIED:2/0`; `etherfi-cash` FDV `$375,349,260 → $399,410,110` (`+$24,060,850`, `vh-000002`) |
| **6. Verify + Independent Dispute Rollback** | `SubmitEvidence` (`sub-1`) + 2× `Attest` (`rev-1`,`rev-2`) + 2× disjoint `ChallengeVerified` (`rev-3`,`rev-4`) | `1562377–1562389` | `VkxFus0c…`, `8Z19pLqe…`, `2ZHprJKd…`, `fM+1jJOf…`, `uRw76uAZ…` | `ev-000003` `VERIFIED` (`$289,460,520 → $308,396,062`, `vh-000003`) → `DISPUTED` **exact baseline restore `$289,460,520`** (`vh-000004`) |
| **7. Live Pending Showcase** | `SubmitEvidence` (`sub-1`) + 1st `AttestEvidence` (`rev-1`) | `1562397`, `1562399` | `smR2Jw4P…`, `w5m0whgh…` | `ev-000004` (`lombard-lbtc`) left `PENDING:1/0` for live inspection |

Full non-abbreviated transaction hashes, wallet addresses, and zero-gas verification outputs are documented in [docs/LIVE-TRANSACTIONS.md](docs/LIVE-TRANSACTIONS.md).

---

## Reproduce & Verify Locally (Zero Keys Required)

### 1. Run Full Unit & Adversarial Test Suite (`gno v1.8.0`)

```bash
gno test -v ./p/evidence
gno test -v ./r/aegisledger
gno lint ./p/evidence ./r/aegisledger
```

Verified audit & benchmark profile (`gno v1.8.0`, `gno lint` exit 0):
- **28/28 unit & adversarial tests PASS** inside the 19 deployed files (`12/12` in `p/evidence` + `16/16` in `r/aegisledger`), covering canonical sealing, RFC 6962 Merkle parity across all tree sizes, zero-float overflow/floor invariants, committee separation, two-step admin handover, full 100-signal archival & rollback, UTF-8/URL validation, and `sanitize/v0` slot escaping.
- **18/18 separate pre-deployment gas scaling benchmarks PASS** (`46/46` combined):
  - Isolated single first-vote `AttestEvidence` net gas: `273,176` (`N=1`) → `310,572` (`N=50`) → `333,022` (`N=200`) (`O(log N)` flat)
  - Single `SubmitEvidence` net gas: `6.71M` (`N=1`) → `7.90M` (`N=50`) → `8.20M` (`N=200`)
  - Paginated read round (`GetLedgerSummaryJSON` + `GetEvidencesPageJSON(0,10)` + `Render("evidences")`): `+1.01%` gas from `N=50` to `N=200` with constant payload bytes

### 2. Query Live Onyx State via Zero-Gas `gnokey query vm/qeval`

```bash
# 1. Inspect versioned RFC 6962 Merkle commitment
gnokey query vm/qeval -remote https://rpc.onyx.testnets.gno.land:443 \
  -data 'gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger.GetMerkleCommitment()'

# 2. Verify live 3-source verified evidence seal on-chain (ev-000002)
gnokey query vm/qeval -remote https://rpc.onyx.testnets.gno.land:443 \
  -data 'gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger.VerifyEvidenceSeal("ev-000002")'

# 3. Inspect exact VERIFIED -> DISPUTED_ROLLBACK valuation audit trail (pendle-boros)
gnokey query vm/qeval -remote https://rpc.onyx.testnets.gno.land:443 \
  -data 'gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger.GetProtocolHistoryPageJSON("pendle-boros", 0, 10)'

# 4. Export strict RFC-8259 ledger summary JSON
gnokey query vm/qeval -remote https://rpc.onyx.testnets.gno.land:443 \
  -data 'gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger.GetLedgerSummaryJSON()'
```

### 3. Open the Zero-Backend Web Explorer Locally

Serve `web/` with any static HTTP server (or visit GitHub Pages):

```bash
python3 -m http.server 8080 --directory web
# Open http://127.0.0.1:8080/
```

---

## Independent Pre-Deployment Security Audit Summary

Before deploying to `onyx-1`, AegisLedger completed a 3-stage adversarial security & cryptographic audit (closing 19 Stage-1 findings + 6 Stage-2 refinements + isolated Gas verification):
- **Consensus & Governance**: Separated submission (0 votes) from accredited reviewer quorum (2 independent reviewers); disjoint non-supporting dispute quorum (2); synthetic genesis demo peer excluded from active voting; two-step pull-over-push `ProposeAdmin` / `AcceptAdmin`.
- **Scalability & Economics**: Unbounded immutable history paired with bounded pending/active queues and finalized-window archival; `O(log N)` RFC 6962 §2.1 `MerkleFrontier`; `O(pageSize)` secondary AVL indexes & clamped pagination; non-payable direct coin guard (`unsafe.OriginSend()`).
- **Cryptography & Input Hygiene**: Length-prefixed canonical SHA-256 seals, lossless multi-source framing (`aegis-sources-v1|`), strict RFC-3629 UTF-8, WHATWG URL §3.5 IPv4/DNS validation, RFC-3339 UTC timestamps, `MinInt64`-safe integer formatters, and slot-accurate `sanitize/v0` Markdown escaping + zero-`innerHTML` Web Explorer rendering.

---

## License & Attribution

- Repository source code is released under the [MIT License](LICENSE).
- Built on [Gno.land](https://gno.land/) using standard library packages (`chain`, `chain/runtime`, `chain/runtime/unsafe`, `crypto/sha256`, `encoding/hex`) and Gno core packages (`gno.land/p/nt/avl/v0`, `gno.land/p/nt/seqid/v0`, `gno.land/p/nt/markdown/sanitize/v0`, `gno.land/p/nt/testutils/v0`, `gno.land/p/nt/uassert/v0`).
