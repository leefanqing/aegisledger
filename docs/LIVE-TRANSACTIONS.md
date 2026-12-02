# AegisLedger — Live Onyx (`onyx-1`) Transaction Ledger

- **Network**: Gno.land Onyx Testnet (`onyx-1`)
- **Public RPC**: `https://rpc.onyx.testnets.gno.land:443`
- **Public Gnoweb Realm**: `https://onyx.testnets.gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger`
- **Public Gnoweb Package**: `https://onyx.testnets.gno.land/p/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/evidence`
- **Locked 19-File Ordinal LF SHA-256**: `02c23b3b6204850bbb9a536c8b33f4b66adce887e77800a24c0e54f7d6779bc2`
- **Live RFC 6962 §2.1 Merkle Commitment**: `rfc6962-v1:4:14c23182f3b345842d7c106c533c7d78a4246bc9affa0a8af0613037584486b9`

## Participating Public Testnet Addresses

| Role | Handle | Public Bech32 Address |
|---|---|---|
| Deployer / Initial Admin | `aegisledger-deployer` | `g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je` |
| Community Submitter | `aegis-sub-1` | `g1tgupmuetlehwjym38zxleqxza068awx0ggkwte` |
| Accredited Reviewer 1 | `sentinel-rev-1` | `g1avmd8p6xu78nduzchncnat4k0xwqj8tz3lvz5f` |
| Accredited Reviewer 2 | `sentinel-rev-2` | `g1xvdc9kxsu8f65uq9qfv4j0xxlz6d5l9ttu5evu` |
| Accredited Reviewer 3 | `sentinel-rev-3` | `g1xskwe0l4tpuaycs3zrreped9cr2scjqpnrllml` |
| Accredited Reviewer 4 | `sentinel-rev-4` | `g1vr42et7c8uc4chg5xzw3uqt9kkpnja0k4t348z` |

## 1. Deployment (`addpkg`)

| Package Path | Block | Gas Used | Full Tx Hash |
|---|---:|---:|---|
| `gno.land/p/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/evidence` | `1562172` | `65,021,590` | `JUknueoWJGEn1UcJ1HDgAnwzE1wmlk+HFXjigY2dY/g=` |
| `gno.land/r/g1zyxq3dwrjyq3f97wgm0att0wpmz5my5x97z0je/aegisledger` | `1562184` | `156,064,514` | `QgRpu3i2awfwI/ObFlo7Z/aZTYJ5KVyeSOp4RwRYVGg=` |

## 2. Accredited Committee Activation (`AddReviewer` ×4 → `ACTIVE:5`)

| Reviewer Handle | Block | Gas Used | Full Tx Hash |
|---|---:|---:|---|
| `sentinel-rev-1` | `1562303` | `9,574,827` | `+03F313EZ8ykK5zjYQht2YTmpwSD3LGK17vXH66FqXw=` |
| `sentinel-rev-2` | `1562304` | `10,829,776` | `cKteS291NtOaiNkpz051e4y9QB0h4Ja8i9Fjg47ZZsY=` |
| `sentinel-rev-3` | `1562306` | `10,756,078` | `+ovgjMI/bPrdxZuBt1/0S1Zh94K3x0hdXGxVw8jWRFk=` |
| `sentinel-rev-4` | `1562308` | `10,752,616` | `lZRh8v+wd/sQ1tvAehWeW3ZqoKi291qeWKSn6WNT2SE=` |

## 3. Permissionless Protocol Onboarding (`RegisterProtocol`)

- **Caller**: `g1tgupmuetlehwjym38zxleqxza068awx0ggkwte` (`aegis-sub-1`)
- **Block**: `1562316` · **Gas Used**: `16,904,204`
- **Full Tx Hash**: `6zdP2I+fZpuR0I4s2B84SOrGhCXzmF0i+JyYpRyBfOM=`
- **Parameters**: `lombard-lbtc` ("Lombard LBTC", `BTC Restaking`, Base FDV `$380,000,000`, 8 factors `[9100,8400,9000,8200,8300,9200,8000,8700]`, initial TGE `7600 bps`)
- **Result**: Composite `86.62%`, initial implied FDV **`$341,679,280`**

## 4. Live Multi-Source Evidence Lifecycle

### Case A — `ev-000002` (`etherfi-cash`, 3-Source Lossless `aegis-sources-v1|` → `VERIFIED:2/0`)
- **Canonical Seal**: `ab7ca471048fcd03a602c06b4420fd24084806b06954486d5bf735834b530d0f`
- **Sources**: `ether.fi Cash` (`https://www.ether.fi/cash`), `ether.fi Documentation` (`https://docs.ether.fi/`), `ether.fi on DeFiLlama` (`https://defillama.com/protocol/ether.fi`)
- **Submit (`aegis-sub-1`)**: Block `1562354` · Gas `29,593,407` · Tx `pcxDmdogutciR+rkMs7oN/JWkWxEfXefqVrUksX3xkg=`
- **Attest 1 (`sentinel-rev-1`)**: Block `1562359` · Gas `9,169,670` · Tx `GZIWrzdRDQG+hHPJb5+9yhaNCcduTGcItx/krndjmAQ=`
- **Attest 2 (`sentinel-rev-2`)**: Block `1562361` · Gas `24,067,246` · Tx `9B4bRd1uyCnZgNiwhFWm6iufUF200vNpJlFV9WruBEE=`
- **Deterministic Revaluation (`vh-000002`)**: `etherfi-cash` TGE `78.00% → 83.00%`, Implied FDV **`$375,349,260 → $399,410,110` (`+$24,060,850`)**

### Case B — `ev-000003` (`pendle-boros`, `VERIFIED` → Disjoint `ChallengeVerified` → `DISPUTED` Exact Rollback)
- **Canonical Seal**: `f33bd4775a5fd9022eee601da9c6e299c99d69d820696934cb5522a2ab89a7a7`
- **Submit (`aegis-sub-1`)**: Block `1562377` · Gas `20,900,493` · Tx `VkxFus0cY9I4JeZt1nV7NLGltelyHvcdD9xQRv06p4k=`
- **Attest 1 (`sentinel-rev-1`)**: Block `1562379` · Gas `9,328,138` · Tx `8Z19pLqe5eXC1TSzQGg2ap+vOmj+VzgCTmgF/DLmRgQ=`
- **Attest 2 (`sentinel-rev-2`)**: Block `1562381` · Gas `24,084,789` · Tx `2ZHprJKdfEF5TJ53ZtPbKk0R+Niv3VVCfUsZeGq4Ohw=` → `VERIFIED` (`vh-000003`: `$289,460,520 → $308,396,062`, TGE `72.00% → 76.71%`)
- **Challenge 1 (`sentinel-rev-3`, disjoint)**: Block `1562387` · Gas `8,516,888` · Tx `fM+1jJOf1y/vw3WRMSE9kWstiVRuUMOfSC16/2JlOdo=`
- **Challenge 2 (`sentinel-rev-4`, disjoint)**: Block `1562389` · Gas `24,842,436` · Tx `uRw76uAZImOxMKKfbqoYum/s8c6dfLry6NKQnpmdxJk=` → `DISPUTED` (`vh-000004`: **exact baseline restore `$308,396,062 → $289,460,520`**, TGE `76.71% → 72.00%`)

### Case C — `ev-000004` (`lombard-lbtc`, Live Open Pending Showcase `PENDING:1/0`)
- **Canonical Seal**: `0250dadbb39ecc8aa95281c55d6d88a1ad4c4986af1e85a9f22b15b38faf4fe7`
- **Submit (`aegis-sub-1`)**: Block `1562397` · Gas `22,394,482` · Tx `smR2Jw4PxM0vdap+bf8tUj58hXIZk/2QdpqH5qGKjv8=`
- **Attest 1 (`sentinel-rev-1`)**: Block `1562399` · Gas `9,490,311` · Tx `w5m0whghLj3HJjec6bkv6VJ2FVpzYi48gzoJYIfZG2I=`
- **Status**: Open `PENDING:1/0` live on-chain showcase record

## 5. Independent Live Verification Receipts (`vm/qeval`)

- `GetMerkleCommitment()` → `rfc6962-v1:4:14c23182f3b345842d7c106c533c7d78a4246bc9affa0a8af0613037584486b9`
- `VerifyEvidenceSeal("ev-000001")` → `OK:4857a223b9c9b85d43c3d48733777b81b021d1a93738f61194b39a17f8171caa`
- `VerifyEvidenceSeal("ev-000002")` → `OK:ab7ca471048fcd03a602c06b4420fd24084806b06954486d5bf735834b530d0f`
- `VerifyEvidenceSeal("ev-000003")` → `OK:f33bd4775a5fd9022eee601da9c6e299c99d69d820696934cb5522a2ab89a7a7`
- `VerifyEvidenceSeal("ev-000004")` → `OK:0250dadbb39ecc8aa95281c55d6d88a1ad4c4986af1e85a9f22b15b38faf4fe7`
- `VerifyExternalPackageWithSources` (`ev-000002`, unchanged) → `SEAL_MATCH:ab7ca471048fcd03a602c06b4420fd24084806b06954486d5bf735834b530d0f`
- `VerifyExternalPackageWithSources` (`ev-000002`, 1-byte claim change `.` → `!`) → `REJECTED:SEAL_MISMATCH:actual=a5fabbd5cce2694ad80c3645daef86c1f37900653268e48bbf0fbc3987f38b48`
