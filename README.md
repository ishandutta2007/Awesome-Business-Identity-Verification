# Awesome-Business-Identity-Verification

## Top Business & Identity Verification (KYB / KYC) Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>

[![Awesome](https://awesome.re)](https://github.com)

[![GitHub_Stars](https://shields.io)](https://github.com)

[![GitHub forks](https://shields.io)](https://github.com)

[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)

[![License: MIT](https://shields.io)](LICENSE)

<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Business & Identity Verification

> 🌟 A curated directory of leading enterprise KYB (Know Your Business) & KYC (Know Your Customer) verification platforms, identity orchestration suites, open-source KYB/KYC onboarding engines, sanctions/PEP screening datasets, biometric liveness & OCR SDKs, and Decentralized Identity (DID) frameworks for **Corporate Entity Verification**, **UBO Discovery**, and **AML Compliance**.

---

## 📌 Overview

As banks, BaaS providers, B2B marketplaces, and fintechs comply with FinCEN CDD/BOI rules, EU AMLD6, and global sanctions mandates, **Business & Identity Verification (KYB / KYC)** automates Secretary of State registry lookups, IRS EIN/TIN matching, Ultimate Beneficial Owner (UBO) discovery, government ID + biometric liveness checks, and ongoing PEP/sanctions monitoring.

This repository tracks the end-to-end business and identity verification stack:

- ☁️ **SaaS / Hosted Platforms**: Dedicated KYB & business underwriting leaders (**Middesk**, **Alloy**, **Sardine**), full-stack identity & biometric verification suites (**Persona**, **Socure**, **Sumsub**, **Onfido / Entrust**, **Jumio**, **Trulioo**), and developer-embedded identity verification (**Stripe Identity**).

- 🛠️ **Open-Source GitHub Projects**: End-to-end open-source KYB/KYC & risk orchestration platforms (**Ballerine**, **OpenSanctions**, **Watchman**), document OCR, MRZ & face-biometrics libraries (**DeepFace**, **InsightFace**, **PaddleOCR**, **PassportEye**, **Tesseract**), and W3C Decentralized Identity / Verifiable Credential wallets (**Hyperledger Aries / ACA-Py**, **Veramo**, **walt.id**, **ORY Kratos**).

- 📑 **Entity & Identity Standards**: Global corporate and identity identifiers (`GLEIF LEI`, `IRS TIN/EIN`, `ICAO 9303 ePassport/MRZ`, `W3C Verifiable Credentials & DIDs`, `eIDAS 2.0`, `FATF Travel Rule`) enabling deterministic entity resolution and tamper-proof credential verification.

---

## 📑 Table of Contents

- [💡 What is Business & Identity Verification (KYB / KYC)?](#-what-is-business--identity-verification-kyb--kyc)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is Business & Identity Verification (KYB / KYC)?

| Layer / Workflow | Verification Data & Signals | Primary Focus |
|:---|:---|:---|
| **KYB (Know Your Business)** | SOS Filings, EIN/TIN, LEI, Litigation & UCC Liens | 🏢 Verifying legal corporate existence, active standing, physical address, NAICS industry classification, and tax ID matching across national registries. |
| **UBO & Sanctions Screening** | Ownership Graphs (25%+), OFAC, EU/UN Lists & PEPs | 🔍 Unwrapping multi-layered corporate shells to identify Ultimate Beneficial Owners and screening entities/officers against global sanctions and adverse media. |
| **KYC & Biometric Liveness** | Government ID OCR, NFC ePassport & 3D Face Match | 🤳 Authenticating beneficial owners and individual users via ID document forensics, passive/active facial liveness, and device/behavioral fraud telemetry. |

---

## 📊 Sector Overview & Market Dynamics

> The global KYC, KYB, and identity verification software market is estimated at **~$15–18 billion in 2026**, growing ~20% year over year toward **$40+ billion by 2031**, driven by stricter beneficial ownership disclosure rules, synthetic identity fraud, and AI deepfake attacks.
>
> The sector is **moderately fragmented, not winner-take-all**: no single vendor holds more than roughly 8–10% of global identity verification spend, because data coverage is country-by-country and sold through local registry and bureau partners. Consolidation is nevertheless pushing the market toward **concentrated sub-segments** — US KYB decisioning (Middesk, Alloy), developer-first IDV (Stripe Identity), and orchestration layers (Alloy, Sardine) each trend toward a handful of winners. Enterprise banks and fintechs increasingly combine **direct registry KYB specialists** (**Middesk**) and **multi-vendor decisioning orchestrators** (**Alloy**, **Sardine**) with **all-in-one global KYC/KYB verification suites** (**Persona**, **Socure**, **Sumsub**, **Trulioo**, **Entrust Onfido**, **Jumio**, **Stripe Identity**) — while open-source engineering teams rely on **Ballerine**, **OpenSanctions**, **Moov Watchman**, and **InsightFace** to self-host compliance pipelines.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial KYB (Know Your Business) and KYC identity verification platforms. Companies are **sorted by size (valuation / acquisition price / revenue, descending)**. Prices are the **published starting tier** (per evaluation or lowest plan fee); where a vendor does not publish a price list, the best publicly documented benchmark is given instead of "custom".

| Product | Company Size (Valuation / Revenue) | Focus & Core Features | KYB / KYC Coverage & Capabilities | Pricing (Starting Tier) | Free Tier / Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Stripe Identity](https://stripe.com/identity)** | **~$159B valuation** (Feb 2025 tender offer; $8.7B+ raised) | 💳 Developer-first identity verification embedded into Stripe, capturing government IDs across 100+ countries, selfie biometrics, and US SSN/ID number checks. | KYC ID + selfie verification (`100+` countries); pairs with Stripe Connect KYB | **$1.50 per ID + selfie verification**; **$0.50 per ID-number lookup** (pay-as-you-go) | **First 50 verifications free** (one-time) + unlimited free test-mode sandbox |
| **[Socure](https://www.socure.com/launch)** | **$5.2B valuation** (2026 round; $744M+ raised) | 🧠 AI-powered digital identity verification and fraud platform (**Predictive DocV**, **Sigma Identity Fraud**, **First-Party Fraud**, and **KYB** business verification). | US & global KYC + KYB entity verification, watchlist screening, and bank account ownership | **Socure Launch self-serve: $0.80 per DocV evaluation**, **$0.90** DocV + watchlist, **$1.00** KYC + fraud + watchlist, **$1.30** with prefill | **$1,000 free production credits every month** (~1,250 DocV checks) + unlimited free sandbox; 500 evaluations/day cap |
| **[Trulioo](https://www.trulioo.com)** | **$1.75B valuation** ($475M+ raised, Series D unicorn) | 🌍 Global identity verification network providing real-time **Business Verification (KYB)** across 195+ countries and **Person Verification (KYC)** for 5B+ consumers. | 450+ global data sources; cross-border corporate registries, UBOs, eIDs, and DocV | **No public list price; Vendr median contract $4,500/year** (observed range **$3,870–$16,050/year**), i.e. from **~$375/month** | **Free sandbox with unlimited non-billable test-entity lookups**; no live free trial published (live access requires a contract) |
| **[Alloy](https://www.alloy.com)** | **$1.55B valuation** ($216.7M raised, Series C unicorn) | 🔗 Identity and fraud risk decisioning platform orchestrating **270+ data sources** across KYB, KYC, transaction monitoring, and ongoing credit/fraud underwriting. | Single-API orchestration of SOS registries, TIN, UBOs, KYC, and AML across 195+ countries | **No public list price; Software Advice benchmark from $25,000/year platform fee**, plus per-evaluation and third-party data pass-through | **Free sandbox + partner trials include up to 1,000 entities at no cost**; no self-serve free-forever plan |
| **[Persona](https://withpersona.com)** | **~$1.5B valuation** ($417M+ raised, Series D unicorn) | 🧩 Configurable identity infrastructure platform offering no-code **Dynamic Flows**, **Persona KYB** (SOS, EIN, UBO discovery), KYC biometrics, and case management. | Global KYC (`200+` countries) + US/international KYB, AML/PEP watchlists, and reusable ID | **Essential plan $250/month** (annual contract) including **500 services/month**, then **$1.50 per extra service** | **60-day free trial with up to 50 services**, no credit card (sandbox by default); no free-forever plan |
| **[Sardine](https://www.sardine.ai)** | **~$660M valuation** (Feb 2025 Series C; $894M after May 2026 extension; $175M raised) | ⚡ AI risk platform unifying **KYB/KYC**, device intelligence, behavioral biometrics, and real-time payment/AML fraud prevention for fintechs, banks, and crypto. | Business KYB + KYC orchestration, behavioral biometrics, ACH/card fraud & sanctions screening | **No public list price; Vendr median contract $95,333/year** (range **$15,000–$254,480/year**) with a minimum monthly commitment | **Free sandbox/demo with test data only**; no public free trial (paid pilot with a monthly commit) |
| **[Onfido (Entrust)](https://www.entrust.com/products/identity-verification)** | **$650M acquisition** (Entrust, April 2024) | 🛡️ AI-driven biometric and document identity verification featuring **Atlas AI**, passive 3D liveness, NFC ePassport reading, and AML screening. | Global KYC (`195+` countries, `2,500+` document types), biometric liveness, and Studio workflows | **£1.39 per document check** at 10,000 checks/year (UK G-Cloud 14), falling to **£0.73** at 1M; biometrics **£0.64 → £0.38**; watchlist **£0.44 → £0.25** | **30-day trial with 100 free verifications** (Microsoft Security Store), plus an unbilled sandbox at 120 requests/minute |

---
