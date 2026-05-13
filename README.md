# Mirage Privacy Protocol — Obfuscation & Escrow Mechanism Analysis

**Author:** Micheal ([@Myke_Kript](https://twitter.com/Myke_Kript))  
**Date:** May 2026  
**Status:** Ongoing Research  
**Track:** Obfuscation Analysis for Azoth and Mirage Network Behavior  

---

## Abstract

This document presents a preliminary technical analysis of Mirage's privacy architecture — specifically its use of transaction-specific escrow contracts and Trusted Execution Environment (TEE) node coordination to achieve transfer indistinguishability on Ethereum L1. The analysis examines whether Mirage's obfuscation holds up under on-chain observation and network-level timing analysis, and outlines a structured research methodology for stress-testing its privacy guarantees in production-like conditions.

---

## 1. Background

Most existing on-chain privacy tools fall into one of two categories:

**Pool-based systems (e.g., Tornado Cash):** Users deposit into a shared liquidity pool and withdraw from it later. Privacy relies on the anonymity set — the larger the pool, the harder it is to link deposits to withdrawals. The fatal flaw: all users inherit each other's risk. A single sanctioned address contaminates the entire pool's reputation.

**Chain-isolated systems (e.g., Zcash, Monero):** Privacy is achieved at the protocol level using cryptographic primitives like zk-SNARKs or ring signatures. The tradeoff is migration — users must leave Ethereum and existing stablecoin infrastructure entirely.

Mirage proposes a third architecture: **per-transaction escrow with TEE-based settlement**, designed to eliminate both tradeoffs.

---

## 2. Core Architecture

### 2.1 Transaction Flow

```
Sender Wallet
     │
     ▼
Unique Escrow Contract (deployed per tx)
     │
     ▼
Azoth TEE Node (Intel SGX)
     │
     ▼
Unlinked EOA (fresh or recycled relay wallet)
     │
     ▼
Recipient Wallet
```

Each transfer follows this path:

1. Sender approves and deposits funds into a **freshly deployed escrow contract**
2. The escrow contract has obfuscated bytecode — block explorers see an unverified contract with no obvious pattern
3. An **Azoth TEE node** (running inside Intel SGX enclave) attests to the deposit and authorizes release
4. Funds are released from the EOA controlled by the TEE to the recipient
5. On-chain, the final transfer appears as a standard ERC-20 transfer from an unrelated wallet

### 2.2 What Makes This Different

| Property | Pool Systems | Chain-Isolated | Mirage |
|---|---|---|---|
| Shared fund commingling | Yes | No | No |
| Requires new chain/token | No | Yes | No |
| On-chain privacy flag | Yes | N/A | No |
| Per-user isolated risk | No | Yes | Yes |
| EVM-native stablecoin | Yes | No | Yes |
| Auditable on demand | No | No | Yes |

---

## 3. Obfuscation Analysis

### 3.1 Contract-Level Obfuscation

Each transfer deploys a **new escrow contract** with deliberately obfuscated bytecode. The goal is to prevent block explorers and analytics tools (Chainalysis, Nansen, Arkham) from fingerprinting Mirage usage.

**Research Questions:**
- Does the bytecode pattern vary sufficiently across deployments to avoid clustering?
- Is the contract deployer address (factory or EOA) itself a consistent on-chain signal?
- Does the gas usage profile of each deployment fall within normal ranges for unverified contracts?

**Initial Observations:**
Even with bytecode obfuscation, consistent factory patterns or deployer addresses could become statistical signals over time. If all Mirage escrow contracts are deployed from the same factory contract or show similar `CREATE2` salt patterns, a determined analyst could cluster them.

### 3.2 Network-Level Obfuscation (Azoth Behavior)

The Azoth network is responsible for coordinating TEE attestation and release authorization. This coordination happens off-chain but may produce observable on-chain artifacts:

**Timing Analysis:**
TEE nodes introduce a coordination delay between escrow deposit and EOA release. If this delay clusters around a consistent range (e.g., 60–90 seconds), it becomes a timing fingerprint. An analyst watching for:
- ERC-20 approvals followed by
- Unverified contract interactions followed by
- EOA transfers ~90 seconds later

...could correlate sender and receiver with reasonable probability over a large sample.

**Research Question:** Does the TEE coordination latency vary enough to prevent reliable timing correlation? Does Mirage introduce artificial jitter?

### 3.3 EOA Relay Analysis

The recipient receives funds from an EOA controlled by the TEE network. Key questions:

- Are these EOAs reused across transactions? If so, they become known "Mirage relay addresses"
- Are they freshly generated per transaction? If so, funding the gas wallet itself may be traceable
- What is the funding source for relay EOA gas? If relay addresses are topped up from a common treasury, that treasury becomes a known Mirage fingerprint

---

## 4. Threat Models

### 4.1 Passive On-Chain Analyst

An analyst scraping Ethereum blocks looks for:
- Clusters of unverified contracts with similar deployment costs (~$5 range)
- Short-lived contracts (created and drained in one or two transactions)
- Subsequent ERC-20 transfers from EOAs with no prior history

**Mirage's Defense:** Obfuscated bytecode + fresh EOAs + transaction-specific contracts reduce clustering. However, at scale, statistical patterns may still emerge.

### 4.2 Active Timing Attacker

An attacker who can observe both the mempool and the final transfer attempts to correlate:
- Transaction A: Wallet → Escrow Contract (timestamp T1)
- Transaction B: EOA → Recipient (timestamp T2)
- If T2 - T1 is consistently within a known range, correlation is possible

**Mirage's Defense:** TEE execution is fast (< 90s on ETH, < 6s on Arbitrum), but consistent latency windows are a known vulnerability in relay-based privacy systems.

### 4.3 Deanonymization via Amounts

If the transferred amount is unique or rare (e.g., exactly $1,337.00 USDC), linking the inflow and outflow becomes trivial regardless of route.

**Mirage's Defense:** No apparent amount obfuscation noted in current architecture. This is a potential gap.

---

## 5. Research Methodology

### Phase 1 — Testnet Mapping (Weeks 1–2)

- Deploy test transfers on Sepolia testnet
- Record: deployer address, contract address, bytecode hash, deployment gas, escrow duration, relay EOA address, final transfer timestamp
- Build a dataset of observable on-chain artifacts per transaction

### Phase 2 — Timing & Pattern Analysis (Weeks 3–4)

- Apply statistical analysis to escrow-to-release latency distribution
- Test whether contract bytecode hashes cluster or show sufficient variance
- Analyze relay EOA funding patterns and reuse frequency

### Phase 3 — Findings & Recommendations (Week 5)

- Publish reproducible analysis scripts (Python + Ethers.js)
- Document identified fingerprinting risks with severity ratings
- Submit findings to Mirage team with suggested mitigations

---

## 6. Tools & Stack

| Tool | Purpose |
|---|---|
| Python + Web3.py | On-chain data collection |
| Ethers.js | Contract interaction on testnet |
| Dune Analytics | Historical query baseline |
| Solidity (Intermediate) | Smart contract inspection |
| Rust (Intermediate) | Reading Azoth node source if open-sourced |
| Jupyter Notebook | Statistical analysis and visualization |

---

## 7. Current Status

This research is **contingent on receiving the Mirage Researcher Grant**. Upon approval, work begins immediately with access to the closed alpha environment and open-sourced repositories.

All findings will be shared exclusively with the Mirage team first, with a 30-day disclosure window before any public release.

---

## 8. References

- Mirage Announces Seed Round and Closed Alpha — [Decrypt, April 2026](https://decrypt.co/364481/mirage-announces-seed-round-and-closed-alpha-for-private-stablecoin-transfers)
- Mirage Documentation — [docs.mirageprivacy.com](https://docs.mirageprivacy.com)
- Researcher Grant Program — [docs.mirageprivacy.com/bounties/researcher-grants](https://docs.mirageprivacy.com/bounties/researcher-grants)
- Tornado Cash Sanctions Analysis — OFAC, August 2022
- "Flash Boys 2.0" — Daian et al., on MEV and on-chain privacy implications

---

## Contact

**Micheal**  
Twitter: [@Myke_Kript](https://twitter.com/Myke_Kript)  
GitHub: [github.com/Micheal5512](https://github.com/)  
Email: Habby5512@gmail.com  

---

*This is independent research. Not affiliated with or endorsed by Mirage Technologies AG.*
