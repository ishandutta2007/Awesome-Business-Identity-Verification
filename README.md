# Awesome-Business-Identity-Verification

# Top Business & Identity Verification (KYB / KYC) Ecosystem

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

> The global KYC, KYB, and identity verification software market exceeds **$15 billion** annually and is accelerating rapidly due to stricter beneficial ownership disclosure rules, synthetic identity fraud, and AI deepfake attacks. Enterprise banks and fintechs increasingly combine **direct registry KYB specialists** (**Middesk**) and **multi-vendor decisioning orchestrators** (**Alloy**, **Sardine**) with **all-in-one global KYC/KYB verification suites** (**Persona**, **Socure**, **Sumsub**, **Trulioo**, **Entrust Onfido**, **Jumio**, **Stripe Identity**)—while open-source engineering teams rely on **Ballerine**, **OpenSanctions**, **Moov Watchman**, and **InsightFace** to self-host compliance pipelines.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial KYB (Know Your Business) and KYC identity verification platforms. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | KYB / KYC Coverage & Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Stripe Identity](https://stripe.com)** | **~$159B–$200B Valuation** ($8.7B+ raised; $159B–$200B tender offer valuation) | 💳 Developer-first identity verification embedded into Stripe capturing government IDs across 100+ countries, selfie biometrics, and US SSN/ID number checks. | KYC ID + selfie verification (`100+` countries); pairs with Stripe Connect KYB | **Pay-as-you-go** (**$1.50 per verification** for ID + selfie; **$0.50** for ID number lookup) | **First 50 verifications free** + unlimited free test-mode sandbox |
| **[Socure](https://socure.com)** | **$4.5B Valuation** ($744M+ raised, Series E unicorn) | 🧠 AI-powered digital identity verification and fraud platform (**Predictive DocV**, **Sigma Identity Fraud**, **First-Party Fraud**, and **KYB** business verification). | US & global KYC + KYB entity verification, watchlist screening, and bank account ownership | **Custom enterprise pricing** (Volume-tiered per-verification API pricing; annual commits) | **No permanent free tier**; tailored enterprise proof-of-concept & accuracy benchmark |
| **[Persona](https://withpersona.com)** | **$1.5B–$2B+ Valuation** ($417M+ raised, Series D unicorn) | 🧩 Configurable identity infrastructure platform offering no-code **Dynamic Flows**, **Persona KYB** (SOS, EIN, UBO discovery), KYC biometrics, and case management. | Global KYC (`200+` countries) + US/international KYB, AML/PEP watchlists, and reusable ID | **$0/month** (Essential free tier); **$250/month** (Startup tier + usage-based verifications) | **Permanent Free Tier** (Up to 500 verifications/month on Essential plan) |
| **[Alloy](https://alloy.com)** | **$1.55B Valuation** ($250M+ raised, Series C unicorn) | 🔗 Identity and fraud risk decisioning platform orchestrating **200+ data sources** across KYB, KYC, transaction monitoring, and ongoing credit/fraud underwriting. | Single-API orchestration of SOS registries, TIN, UBOs, KYC, and AML across 195+ countries | **Custom enterprise pricing** (Platform fee + per-evaluation volume tiers; starts ~$1,500+/mo) | **No permanent free tier**; custom sandbox environment & workflow demo |
| **[Trulioo](https://trulioo.com)** | **$1.75B Valuation** ($475M+ raised, Series D unicorn) | 🌍 Global identity verification network providing real-time **Business Verification (KYB)** across 195+ countries and **Person Verification (KYC)** for 5B+ consumers. | 450+ global data sources; cross-border corporate registries, UBOs, eIDs, and DocV | **Custom enterprise / mid-market pricing** (Annual commitment + per-query tiered pricing) | **No permanent free tier**; developer sandbox & sample registry lookup demo |
| **[Onfido (Entrust)](https://onfido.com)** | **~$1.2B+ Acquisition** (Acquired by Entrust in 2024; $200M+ pre-acquisition VC) | 🛡️ AI-driven biometric and document identity verification (**Real Identity Platform**) featuring **Atlas AI**, passive 3D liveness, NFC ePassport reading, and AML screening. | Global KYC (`195+` countries, `2,500+` document types), biometric liveness, and Studio workflows | **Custom / Usage-based pricing** (Starts **~$1.00–$3.00 per check** depending on volume & modules) | **Free developer sandbox** with test tokens and SDK simulators |
| **[Sardine](https://sardine.ai)** | **$515M+ Valuation** ($75M+ raised, Series B) | ⚡ AI risk platform unifying **KYB/KYC**, device intelligence, behavioral biometrics, and real-time payment/AML fraud prevention for fintechs, banks, and crypto. | Business KYB + KYC orchestration, behavioral biometrics, ACH/card fraud & sanctions screening | **Custom platform pricing** (Starts **~$1,500–$2,500+/month** based on API checks and volume) | **No permanent free tier**; interactive risk sandbox & live demo upon inquiry |
