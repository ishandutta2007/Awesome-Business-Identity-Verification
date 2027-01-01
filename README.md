<div align="center">
  <img src="assets/banner.svg" alt="Awesome Business and Identity Verification banner — KYB registry checks, UBO discovery, KYC biometrics and AML screening" width="100%">
</div>

<h1 align="center">🔎 Awesome Business &amp; Identity Verification — KYB, KYC &amp; AML</h1>

<p align="center"><strong>Compare KYB (Know Your Business) and KYC (Know Your Customer) platforms, identity verification APIs, UBO discovery tools, sanctions screening engines and open-source onboarding software — with real pricing and free-tier limits.</strong></p>

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="#-sector-overview--market-dynamics"><img src="https://img.shields.io/badge/Market-~%2415--18B-blue?style=flat-square" alt="Market size"/></a> <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"/></a> <a href="#-how-to-contribute"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"/></a> <a href="https://github.com/ishandutta2007/Awesome-Business-Identity-Verification/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Business-Identity-Verification?style=social" alt="GitHub_Stars"/></a> <a href="https://github.com/ishandutta2007/Awesome-Business-Identity-Verification/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Business-Identity-Verification?style=social" alt="GitHub forks"/></a> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

---

# 🚀 Awesome Business & Identity Verification (KYB / KYC)

> 🌟 A curated directory of leading enterprise KYB (Know Your Business) & KYC (Know Your Customer) verification platforms, identity orchestration suites, open-source KYB/KYC onboarding engines, sanctions/PEP screening datasets, biometric liveness & OCR SDKs, and Decentralized Identity (DID) frameworks for **Corporate Entity Verification**, **UBO Discovery**, and **AML Compliance**.

**In this list:** [KYB API & business verification vendors](#️-saas--hosted-platforms) · [KYC / identity verification pricing](#️-saas--hosted-platforms) · [open-source KYC software](#️-open-source-github-projects) · [UBO & beneficial ownership registers](#️-open-source-github-projects) · [sanctions & PEP screening](#️-open-source-github-projects) · [face liveness & document OCR](#️-open-source-github-projects) · [W3C DID & Verifiable Credentials](#️-open-source-github-projects).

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

- [❓ FAQ](#-frequently-asked-questions)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)

- [💖 Support](#-support)

- [🔎 Keywords](#-keywords)

- [📈 Star History](#-star-history)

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
| **[secuveri](https://secuveri.com)** | **Early stage** (Swiss GmbH, founded 2026) | 🇨🇭 Swiss identity and age verification API: ID documents with NFC chip reading, selfie liveness and face match, morph and deepfake detection, plus swiyu (Swiss E-ID wallet) credentials in beta. EU hosting (Vienna). | KYC (ID document + selfie), sanctions/PEP screening and proof of address; no KYB | **CHF 0.89 per ID check**; **CHF 1.19** KYC + AML; **CHF 0.29** age check (pay per use) | **50 free verifications every month** + free sandbox; CHF 50 live credit on approval |

---

## 🛠️ Open-Source GitHub Projects

Self-hostable building blocks for KYB/KYC pipelines: onboarding orchestration, corporate-registry and beneficial-ownership data, sanctions/PEP screening, OCR & MRZ extraction, face biometrics, and W3C Decentralized Identity. Stars_Counts are pulled from the GitHub API and the table is **sorted by GitHub_Stars (descending)** — click a badge to open that repository's stargazers.

### ⭐ Top Open-Source Repositories (Ranked by Stars)

| Project | GitHub_Stars | Layer | What it does |
|:---|:---|:---|:---|
| **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** [![GitHub_Stars](https://img.shields.io/github/stars/PaddlePaddle/PaddleOCR?style=social&color=white)](https://github.com/PaddlePaddle/PaddleOCR/stargazers) | 93.7k | 🔤 Document OCR | Production OCR toolkit (detection + recognition + layout) used to extract name, DOB, address and document number from ID cards and passports; 80+ language models. |
| **[Tesseract OCR](https://github.com/tesseract-ocr/tesseract)** [![GitHub_Stars](https://img.shields.io/github/stars/tesseract-ocr/tesseract?style=social&color=white)](https://github.com/tesseract-ocr/tesseract/stargazers) | 77.8k | 🔤 Document OCR | The reference open-source OCR engine; the default choice for cheap server-side text extraction from KYC documents and MRZ fallbacks. |
| **[InsightFace](https://github.com/deepinsight/insightface)** [![GitHub_Stars](https://img.shields.io/github/stars/deepinsight/insightface?style=social&color=white)](https://github.com/deepinsight/insightface/stargazers) | 30.4k | 🧬 Face biometrics | 2D/3D face detection, alignment, recognition and attribute models (ArcFace, RetinaFace) — the backbone of self-hosted face-match and liveness pipelines. |
| **[EasyOCR](https://github.com/JaidedAI/EasyOCR)** [![GitHub_Stars](https://img.shields.io/github/stars/JaidedAI/EasyOCR?style=social&color=white)](https://github.com/JaidedAI/EasyOCR/stargazers) | 30.2k | 🔤 Document OCR | Ready-to-use OCR for 80+ languages with a three-line Python API; a fast way to prototype ID-document field extraction. |
| **[DeepFace](https://github.com/serengil/deepface)** [![GitHub_Stars](https://img.shields.io/github/stars/serengil/deepface?style=social&color=white)](https://github.com/serengil/deepface/stargazers) | 23.8k | 🧬 Face biometrics | Python face recognition/verification framework wrapping ArcFace, Facenet and others, with anti-spoofing models for selfie-vs-ID face comparison. |
| **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers) | 14.0k | 🪪 Identity & access | Headless identity server for registration, login, MFA and account recovery — the identity layer most self-hosted onboarding stacks build on. |
| **[CompreFace](https://github.com/exadel-inc/CompreFace)** [![GitHub_Stars](https://img.shields.io/github/stars/exadel-inc/CompreFace?style=social&color=white)](https://github.com/exadel-inc/CompreFace/stargazers) | 8.4k | 🧬 Face biometrics | Self-hosted face-recognition service with a REST API and UI, so teams can add face match without training models. |
| **[Ballerine](https://github.com/ballerine-io/ballerine)** [![GitHub_Stars](https://img.shields.io/github/stars/ballerine-io/ballerine?style=social&color=white)](https://github.com/ballerine-io/ballerine/stargazers) | 2.5k | 🧭 KYB/KYC orchestration | Open-source risk decisioning and onboarding engine: case management, KYB/KYC flows, document collection and pluggable verification vendors. |
| **[OpenSanctions](https://github.com/opensanctions/opensanctions)** [![GitHub_Stars](https://img.shields.io/github/stars/opensanctions/opensanctions?style=social&color=white)](https://github.com/opensanctions/opensanctions/stargazers) | 892 | 🚫 Sanctions & PEPs | The open sanctions/PEP dataset and FollowTheMoney entity model; the data backbone behind most self-hosted AML screening. |
| **[Veramo](https://github.com/decentralized-identity/veramo)** [![GitHub_Stars](https://img.shields.io/github/stars/decentralized-identity/veramo?style=social&color=white)](https://github.com/decentralized-identity/veramo/stargazers) | 546 | 🪪 DID & Verifiable Credentials | Modular agent framework for issuing, holding and verifying W3C Verifiable Credentials over DIDs (did:web, did:key, did:ethr). |
| **[Moov Watchman](https://github.com/moov-io/watchman)** [![GitHub_Stars](https://img.shields.io/github/stars/moov-io/watchman?style=social&color=white)](https://github.com/moov-io/watchman/stargazers) | 527 | 🚫 Sanctions & PEPs | Go service exposing OFAC, EU, UK and UN sanctions lists plus US BIS/SSI data as a searchable screening API for onboarding. |
| **[ACA-Py](https://github.com/openwallet-foundation/acapy)** [![GitHub_Stars](https://img.shields.io/github/stars/openwallet-foundation/acapy?style=social&color=white)](https://github.com/openwallet-foundation/acapy/stargazers) | 494 | 🪪 DID & Verifiable Credentials | Hyperledger Aries Cloud Agent (Python) for issuing and verifying credentials between businesses, wallets and regulators. |
| **[PassportEye](https://github.com/konstantint/PassportEye)** [![GitHub_Stars](https://img.shields.io/github/stars/konstantint/PassportEye?style=social&color=white)](https://github.com/konstantint/PassportEye/stargazers) | 472 | 🛂 MRZ extraction | Python library for ICAO 9303 MRZ location, OCR and checksum validation on passport and ID images — the compliance-grade alternative to raw OCR. |
| **[walt.id Identity](https://github.com/walt-id/waltid-identity)** [![GitHub_Stars](https://img.shields.io/github/stars/walt-id/waltid-identity?style=social&color=white)](https://github.com/walt-id/waltid-identity/stargazers) | 331 | 🪪 DID & Verifiable Credentials | Open-source issuer, verifier and wallet stack for W3C VCs, SD-JWT, mDOC and eIDAS 2.0 / EUDI-aligned flows. |
| **[Nomenklatura](https://github.com/opensanctions/nomenklatura)** [![GitHub_Stars](https://img.shields.io/github/stars/opensanctions/nomenklatura?style=social&color=white)](https://github.com/opensanctions/nomenklatura/stargazers) | 275 | 🕸️ Entity resolution | Entity-matching and deduplication toolkit used to resolve companies, officers and beneficial owners across registries and sanctions lists. |
| **[yente](https://github.com/opensanctions/yente)** [![GitHub_Stars](https://img.shields.io/github/stars/opensanctions/yente?style=social&color=white)](https://github.com/opensanctions/yente/stargazers) | 190 | 🚫 Sanctions & PEPs | Self-hosted screening API (OpenSanctions + Senzing) with match scoring, batch screening and dataset updates. |
| **[SSI-SDK](https://github.com/Sphereon-Opensource/SSI-SDK)** [![GitHub_Stars](https://img.shields.io/github/stars/Sphereon-Opensource/SSI-SDK?style=social&color=white)](https://github.com/Sphereon-Opensource/SSI-SDK/stargazers) | 75 | 🪪 DID & Verifiable Credentials | TypeScript SDK for DIDs, VCs, OpenID4VC and SIOPv2, for embedding credential verification into a Node/Kubernetes service. |
| **[OpenOwnership Register](https://github.com/OpenOwnership/register)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenOwnership/register?style=social&color=white)](https://github.com/OpenOwnership/register/stargazers) | 20 | 🏢 Beneficial ownership | Reference implementation of a public beneficial-ownership (UBO) register built on the BODS data standard. |

---

## ❓ Frequently Asked Questions

### What is KYB (Know Your Business) verification?

KYB is the business equivalent of KYC: a platform checks that a company legally exists, is in good standing, and that the people who own or control it are who they claim to be. A typical **KYB API** call combines Secretary of State registry data, an IRS EIN/TIN match, a GLEIF LEI lookup, UCC lien and litigation checks, and UBO (Ultimate Beneficial Owner) discovery from ownership filings.

### What is the difference between KYC and KYB?

**KYC (Know Your Customer)** verifies an individual — government ID, selfie or liveness check, SSN/national ID match, and sanctions/PEP screening. **KYB (Know Your Business)** verifies a legal entity and then links it to verified individuals through beneficial-ownership data. Most regulated onboarding needs both: verify the company, then verify its directors and 25%+ owners with KYC.

### Which is the best KYB / KYC provider in 2026?

There is no single best vendor — it depends on coverage and budget. For developer-first **identity verification pricing**, Stripe Identity starts at **$1.50 per verification**; for self-serve KYC with monthly credits, Socure Launch starts at **$0.80 per evaluation** with **$1,000 free credits every month**; for global cross-border KYB coverage, Trulioo and Alloy orchestrate hundreds of registries and data sources. Compare the pricing and free-tier columns above before shortlisting two or three vendors for a pilot.

### Is there an open-source KYC / KYB solution?

Yes. **Ballerine** is the leading open-source KYB/KYC onboarding and risk orchestration engine. For the data and biometric layers, teams combine **OpenSanctions** or **Moov Watchman** for sanctions/PEP screening, **Tesseract**, **PaddleOCR** or **PassportEye** for document and MRZ extraction, and **InsightFace**, **DeepFace** or **CompreFace** for face match and liveness. All of them are listed in the open-source table above with Stars_Counts.

### How much does business verification cost?

Published starting rates in 2026 run from about **$0.73–$1.50 per document or identity check** at volume, while orchestration platforms are sold as annual contracts (Vendr median: **$4,500/year for Trulioo**, **$25,000/year entry for Alloy**, **$95,333/year for Sardine**). KYB checks that unwrap ownership graphs typically cost several times more than a single KYC check.

### How do I choose between a KYB specialist and an identity orchestration platform?

Pick a **KYB specialist** (e.g. Middesk, Trulioo) when registry depth, UBO discovery and entity resolution are the hard part. Pick an **orchestration platform** (e.g. Alloy, Sardine) when you already use multiple data vendors and need one decisioning layer, policy engine and audit trail across KYC, KYB, fraud and ongoing monitoring.

---

## 🤝 How to Contribute

Contributions are welcome — this list stays useful only if it stays current:

1. 🍴 Fork the repository and create a branch (`git checkout -b add-vendor`).
2. ➕ Add the product or project in the correct section, keeping tables sorted (SaaS by company size, open source by stars).
3. 💵 For SaaS entries, include a **specific published starting price** and a **concrete free-tier or trial limit** — "custom" and "N/A" are not accepted.
4. ✅ Open a pull request describing the change and a source for any pricing figure.

Found stale pricing or a dead link? Please open an issue.

---

## ⚖️ Disclaimer

This list is a community resource, not legal, tax or compliance advice. Pricing, valuations and free-tier limits change frequently and are compiled from vendor pricing pages and public buyer benchmarks (Vendr, G-Cloud listings, vendor docs) as of **December 2026** — always confirm current terms with the vendor before purchasing. All trademarks belong to their respective owners. No vendor paid for inclusion or placement.

---

## 💖 Support

Thank you for reading! 🙏 If this list saved you hours of vendor research, please help it reach the next person comparing KYB/KYC platforms:

- ⭐ **Star** this repository — it is the single biggest signal that helps others find it.
- 🍴 **Fork** it to keep your own shortlist, or send a pull request with a missing vendor.
- 📣 **Share** it with your compliance, risk or fintech engineering team (LinkedIn, X, Slack, internal docs).
- 🐛 **Report** outdated pricing or broken links via an issue.

☕ If you'd like to support the maintenance work directly, you can **buy me a coffee** through my GitHub Sponsors dashboard:

<div align="center">

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-Sponsor-ff69b4?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Buy me a coffee via GitHub Sponsors" /></a>

</div>

---

## 🔎 Keywords

`KYB` · `KYC` · `know your business` · `know your customer` · `business verification API` · `identity verification` · `IDV` · `UBO discovery` · `beneficial ownership` · `AML screening` · `sanctions screening` · `PEP screening` · `OFAC` · `FinCEN BOI` · `AMLD6` · `eIDAS 2.0` · `document verification` · `biometric liveness` · `face match` · `MRZ OCR` · `ePassport NFC` · `onboarding orchestration` · `fraud prevention` · `synthetic identity` · `W3C Verifiable Credentials` · `DID` · `open source KYC` · `awesome list`

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Business-Identity-Verification&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Business-Identity-Verification&type=date&legend=top-left)

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Business-Identity-Verification&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Business-Identity-Verification_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Business-Identity-Verification_growth.svg">
  </picture>
</a>
