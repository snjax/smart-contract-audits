# Smart Contract Security Audits — Igor Gulamov (`snjax`)

Public track record of smart-contract and zk-circuit security audits by **Igor Gulamov**
(`snjax`) — independent security researcher specializing in **zkSNARKs**, **Layer-2 rollups**,
and **DeFi protocols**.

- GitHub: https://github.com/snjax
- Twitter / X: https://x.com/igorgulamov
- LinkedIn: https://ae.linkedin.com/in/igorgulamov
- ethresear.ch: https://ethresear.ch/u/snjax

---

## At a glance

- **14 smart-contract / zk-circuit audits** delivered (2019–2022)
- **9 audits for 1inch Network** (Aggregation Router V3–V5, Limit Order V1–V3, Liquidity, Farming, Vesting)
- **Ethereum Foundation–funded audit work** on zk-rollup infrastructure (Hubble, Zkopru)
- **Critical findings** in production zk-rollup contracts (Zkopru `BurnAuction.sol`)
- Discovered an **architectural flaw in the Plasma Prime design** that renders the entire concept unviable

---

## Ethereum Foundation grant work

A core part of this track record is security work on Ethereum Layer-2 infrastructure funded by
the **Ethereum Foundation Ecosystem Support Program (ESP)**.

### Hubble — Optimistic Rollup (EF ESP grant, Q4 2020)

Grant awarded **directly to Igor Gulamov** by the Ethereum Foundation for a security audit of
Hubble, an optimistic rollup hub.

> "Igor Gulamov for Hubble Audit: Security audit of Hubble, an optimistic rollup hub allowing
> creation of multiple chains with the same interface for increased interoperability between
> ORU chains."

- **Proof:** [EF Blog — ESP Allocation Update Q4 2020](https://blog.ethereum.org/2021/03/22/esp-allocation-update-q4-2020)

### Zkopru — zk-SNARK + Optimistic Rollup (Ethereum Foundation project, 2021)

Independent audit of the Zkopru smart contracts and zk-SNARK circuits — an Ethereum
Foundation–funded L2 for private transactions (the v1 review was commissioned by the EF from
Least Authority; the v2 review below was performed by Igor Gulamov).

- **Findings:** 1 Critical (`BurnAuction.sol` — anyone could withdraw the auction balance),
  1 Major (incorrect empty-node computation in `MerkleTree.sol`), plus multiple circuit/contract warnings
- **Proof:** [Zkopru v2 Audit Report](https://github.com/zkopru-network/resources/blob/main/audits/v2/AUDIT-REPORT.md)

---

## Plasma Prime architectural flaw

Discovered an architectural flaw in the **Plasma Prime** design that makes the entire Plasma
Prime concept unviable.

- [Discussion on ethresear.ch](https://ethresear.ch/t/short-s-nt-ark-exclusion-proofs-for-plasma/4438/5)

---

## Full audit list

| # | Project | Client | Role | Year | Report |
|---|---------|--------|------|------|--------|
| 1 | Open Enterprise — Token Manager | Aragon / Autark | MixBytes team | 2019 | [Report](https://github.com/mixbytes/audits_public/blob/master/Aragon/Open%20Enterprise/TokenManager.md) |
| 2 | Protocol V2 | AAVE | MixBytes team | 2020 | [Report](https://github.com/mixbytes/audits_public/tree/master/AAVE/protocol%20v2) |
| 3 | Liquidity Protocol (Mooniswap V2) | 1inch Network | Independent | 2020 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Liquidity%20Protocol/Gulamov%20-%201inch%20Liquidity%20Protocol%20audit.pdf) |
| 4 | Aggregation Protocol V3 | 1inch Network | Independent | 2020 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Aggregation%20Protocol%20V3/Gulamov%20-%201inch%20v3%20Audit%20Report.pdf) |
| 5 | Vesting Contract (1INCH token) | 1inch Network | Independent | 2020 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Vesting%20Contract/Gulamov%20-%201inch%20Vesting%20Contract%20audit.pdf) |
| 6 | Limit Order Protocol V1 | 1inch Network | Independent | 2021 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Limit%20Order%20Protocol/LimitSwap%20audit.pdf) |
| 7 | Limit Order Protocol V2 | 1inch Network | Independent | 2021 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Limit%20Order%20Protocol%20V2/1Inch%20Limit%20Order%20Protocol_IgorGulamov.pdf) |
| 8 | Aggregation Protocol V4 | 1inch Network | Independent | 2021 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Aggregation%20Protocol%20V4/1inch%20Aggregation%20Router%20v4%20Audit_Igor%20Gulamov.pdf) |
| 9 | Farming Contracts | 1inch Network | Independent | 2021 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Liquidity%20Protocol/Farming/Gulamov%20-%201inch%20Farming%20audit.pdf) |
| 10 | Aggregation Router V5 & Limit Order V3 | 1inch Network | Independent | 2022 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Aggregation%20Pr.%20V5%20and%20Limit%20Order%20Pr.V3/1inch%20Aggregation%20Router%20V5_IgorGulamov.pdf) |
| 11 | Multi-Farming Contracts V3 | 1inch Network | Independent | 2022 | [PDF](https://github.com/1inch/1inch-audits/blob/master/Multi-Farming%20Contracts%20V3/1inch%20Multi-Farming%20Contracts%20V3_Gulamov.pdf) |
| 12 | Protocol V2 (derivatives) | Opium Network | Independent | 2021 | [PDF](https://github.com/OpiumProtocol/opium-protocol-v2/blob/main/audits/Opium%20protocol%20audit.pdf) · [Docs](https://docs.opium.network/security-and-audits/audit) |
| 13 | Zkopru (zk-Optimistic Rollup) | Ethereum Foundation | Independent | 2021 | [Report](https://github.com/zkopru-network/resources/blob/main/audits/v2/AUDIT-REPORT.md) |
| 14 | Hubble (Optimistic Rollup) | Ethereum Foundation (ESP) | Independent | Q4 2020 | [EF Grant](https://blog.ethereum.org/2021/03/22/esp-allocation-update-q4-2020) |

All 1inch audit reports are published in the official repository:
**https://github.com/1inch/1inch-audits**

---

## Specialization

- **Zero-knowledge:** zkSNARKs, circom circuits, zk-rollups
- **Layer-2:** optimistic rollups, Plasma
- **DeFi:** DEX aggregators, AMMs/liquidity protocols, limit orders, derivatives, vesting & farming

---

*This page lists publicly verifiable audit work and grants. Each entry links to a primary
source (audit report, client repository, or grant announcement).*
