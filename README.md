# GAIA Protocol

**Decentralized compute for environmental science.**

GAIA connects GPU owners with conservation scientists — trustlessly. No founder. No company. No central control.

---

## What GAIA Is

Environmental science is bottlenecked by compute. Organizations like the [Elephant Listening Project](https://elephantlisteningproject.org/) have over 1 million hours of audio and no resources to analyze it. The [Snow Leopard Trust](https://snowleopard.org/) has 1.3 million camera trap images and a $15,000 annual ML budget. Rainforest Connection takes 4.5 months to train a single species model.

GAIA solves this by creating a decentralized GPU marketplace where:

- **Scientists** submit environmental ML tasks and pay with GAIA tokens
- **Node operators** run GPU inference and earn GAIA tokens
- **Validators** verify correctness via the Freivalds algorithm + 3-node quorum
- **Oracle nodes** anchor results to GBIF, iNaturalist, IUCN Red List, and Global Forest Watch

**Every computation is trustless and verifiable. No single entity controls the protocol.**

---

## Repositories

| Repo | Description |
|------|-------------|
| [protocol](https://github.com/gaia-compute-network/protocol) | Core protocol — architecture, governance, token economics, validation logic |
| [website](https://github.com/gaia-compute-network/website) | Public landing page |
| [whitepaper](https://github.com/gaia-compute-network/whitepaper) | Technical whitepaper (v0.5) |

---

## Protocol Design

| Property | Value |
|----------|-------|
| Token supply | 21,000,000 GAIA (fixed) |
| Validation | Freivalds algorithm, ≥3-node quorum, Byzantine fault tolerance |
| Oracle | Frozen ML model, weights hash anchored in genesis block |
| Governance | Conviction voting, 90% supermajority for protocol changes |
| Founder control | 18-month time-lock, then fully autonomous |
| Regulatory | MiCA Title II (EU), utility token classification |

---

## Scientific Reference Oracles

GAIA does not define what counts as environmental science. External institutions do:

- **GBIF** — Global Biodiversity Information Facility (species occurrence data)
- **iNaturalist** — Community-verified observations (2B+ records)
- **IUCN Red List** — Species threat status methodology
- **Global Forest Watch** — Deforestation and land-use baselines
- **IPBES** — Biodiversity science panel (scientific counterpart to IPCC)

---

## No Founder Design

> *"There will be no founder."*

After the Genesis Ceremony, no individual holds privileged access. All founder keys are time-locked for 18 months and then automatically expire. The protocol runs without anyone — like Bitcoin, but for environmental compute.

The Genesis Ceremony follows the [Zcash Powers of Tau](https://z.cash/technology/paramgen/) model: 9+ participants from ≥5 countries, hardware destroyed afterward, full public livestream.

---

## Join

- 🔬 **Scientists** — Bring your dataset. We route it to verified compute at 1/10th the cost.
- ⚡ **Node operators** — Bring your GPU. Run inference. Earn GAIA tokens.
- 🛠️ **Developers** — Build on GAIA. Integrate the protocol. Help scale science infrastructure.

See [CONTRIBUTING.md](https://github.com/gaia-compute-network/protocol/blob/main/CONTRIBUTING.md) to get started.

---

*Apache 2.0 License. No company. No CEO. No VC. Just code.*
