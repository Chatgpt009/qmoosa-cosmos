# Cosmos Hub / IBC — QMoosa PQC Project Collection (`qmoosa-cosmos`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **Cosmos Hub / IBC** (`cosmos`)
- **Ecosystem / VM:** Appchain Hub · `CometBFT / CosmWasm`
- **Primary Wallets:** Keplr / Leap
- **PQC Migration Note:** Sovereign appchains allow custom ML-DSA signers
- **Total Unique Projects in this Repo:** **2,500** (creature: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-cosmos/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **Cosmos Hub / IBC**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 23 | `OUR` | Ouroboros Prime | `creature` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 63 | `JOR` | Jormungandr Prime | `creature` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 103 | `CHI` | Chimera Prime | `creature` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 143 | `UNIC` | Unicorn Prime | `creature` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 183 | `KRAK` | Kraken Alpha | `creature` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 223 | `MAKA` | Makara Alpha | `creature` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 263 | `TGFY` | Ziz Alpha | `creature` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 303 | `AJUW` | Garuda Beta | `creature` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 343 | `HNJU` | Thunderbird Beta | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 383 | `OQYS` | Anzu Beta | `creature` | `B36/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 423 | `VUNQ` | Quetzalcoatl Beta | `creature` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 463 | `CYCO` | Hydra Gamma | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 503 | `KBRM` | Buraq Gamma | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 543 | `RFGK` | Cerberus Gamma | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 583 | `YIVI` | Leviathan Delta | `creature` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
