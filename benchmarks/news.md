---
title: "iGaming Compliance News: 2025–2026 Regulation Radar for Operators"
canonical_url: "https://scaleavant.com/news/"
tags: ["igaming", "riskmanagement", "payments", "benchmarks"]
---

![iGaming Compliance News: 2025–2026 Regulation Radar for Operators](https://scaleavant.com/media/2026/12/creatives/social_creative_p822_github.webp)

# iGaming Compliance News: 2025–2026 Regulation Radar for Operators

> **Summary:** Our **iGaming compliance news** and **Regulation Radar** tracks primary 2025–2026 rule changes from gambling regulators and card schemes and translates each mandate into concrete back-office updates for casino operators. Key rules now in force or taking effect include **Sweden's expanded gambling credit ban (1 May 2026)**, **UK DMCC Act ADR accreditation (6 April 2026)**, **Visa VAMP 1.5% combined fraud and dispute enforcement (1 April 2026)**, **Great Britain's 10× bonus wagering cap (19 January 2026)**, **Great Britain's RTS 14B ban on reverse withdrawals (31 October 2025)**, and **Curaçao's cumulative NAf 4,000 CDD rule**.

- **Canonical URL:** https://scaleavant.com/news/
- **Primary Topic:** igaming compliance news
- **Dataset DOI:** [10.5281/zenodo.23984769](https://doi.org/10.5281/zenodo.23984769)


## Quantitative Benchmark Table

| Metric | 2026 Benchmark | Source |
|---|---|---|
| Sweden expanded credit gambling ban | **1 May 2026** | Swedish Gambling Act / Spelinspektionen (2026) |
| Visa VAMP merchant Excessive cap | **1 Apr 2026 (1.5%)** | Visa Acquirer Monitoring Program Rules |
| UK DMCC Act ADR transition | **6 Apr 2026** | UK DMCC Act 2024 / UKGC Guidance |
| UKGC bonus wagering cap | **19 Jan 2026 (10×)** | UKGC LCCP Promotional Rules |
| UK RTS 14B reverse withdrawal ban | **31 Oct 2025** | UKGC Remote Technical Standards 14B & 12 |
| Curaçao CGA cumulative CDD threshold | **NAf 4,000** | Curaçao CGA AML/CFT Regulations (May 2024) |


## What is the ScaleAvant Regulation Radar and how should operators use it?

**iGaming compliance news** is often buried in 80-page regulator consultation PDFs, card-scheme bulletin updates, or legal trade press that never explains what your product, risk, support, or cashier team actually needs to change in the back office. The **ScaleAvant Regulation Radar** tracks primary publications from gambling regulators (**UKGC, MGA, Spelinspektionen, KSA, DGOJ, GGL, AGCO, Curaçao CGA**) and payment schemes (**Visa, Mastercard, FinCEN, FINTRAC, EU AML Authority**) and translates every rule change into a concrete **Operator Action Checklist**.

Every regulatory brief below follows a strict three-part operational format: **What Changed & Effective Date**, **Which Operational Workstream Is Impacted (Launch, Risk/KYC, Support, or Payments)**, and **What Operators Must Update Right Now**.

| Effective Date | Jurisdiction / Scheme | Rule / Standard | Primary Impacted Team | Immediate Operator Action Required |
|---|---|---|---|---|
| **1 May 2026** | **Sweden (Spelinspektionen / Riksdag)** | **Expanded Credit Ban for Gambling** | Payments & Cashier | Block all credit cards, credit-linked e-wallets, and buy-now-pay-later / loan-funded payment instruments on Swedish cashiers |
| **6 April 2026** | **Great Britain (UKGC / DMCC Act 2024)** | **New ADR Accreditation Framework** | Player Support & Legal | Verify your Alternative Dispute Resolution (ADR) provider holds updated accreditation under the Digital Markets, Competition and Consumers Act 2024 |
| **1 April 2026** | **Global Card Schemes (Visa)** | **Visa VAMP 1.5% Merchant Excessive Threshold Enforcement** | Payments & Fraud | Keep combined `(TC40 Fraud + TC15 Disputes) / Settled Visa Tx` below 1.5% (and below acquirer portfolio trigger of 0.5%–0.7%); cap retries at 20 per 30 days |
| **19 January 2026** | **Great Britain (UKGC LCCP)** | **10× Bonus Wagering Cap & Ban on Mixed-Product Bonuses** | Launch, CRM & Risk | Cap all British promotional wagering requirements at ≤10× bonus amount; prohibit cross-vertical casino+sportsbook bonus conditions |
| **31 October 2025** | **Great Britain (UKGC RTS 14B & RTS 12)** | **Prohibition on Reverse Withdrawals & Mandatory Deposit Limit Prompts** | Cashier, PAM & Support | Permanently disable withdrawal cancellation (`reverse withdrawal`) in PAM/cashier; prompt all new customers to set financial limits before first deposit |
| **28 February 2025** | **Great Britain (UKGC LCCP)** | **Light-Touch Financial Vulnerability Checks (£150 / £500)** | Risk, KYC & RG | Run automated public-record financial vulnerability checks at £150 net deposits/30 days or £500/365 days |
| **2024–2026 Ongoing** | **Curaçao (CGA / LOK & AML Regulations)** | **LOK Licensing Transition & Cumulative NAf 4,000 CDD Rule** | Launch, Risk & KYC | Trigger mandatory CDD when cumulative deposits + withdrawals since account opening reach NAf 4,000 (calculated daily, effective 15 May 2024) |

Explore how regulator enforcement trends are evolving in our interactive [Gambling Regulator Fines and AML Enforcement Tracker](https://scaleavant.com/research/aml-enforcement-tracker/).

## May 2026 Brief: How does Sweden's expanded gambling credit ban change cashier routing?

Effective **1 May 2026**, Sweden's expanded prohibition on credit-funded gambling closes the remaining loopholes beyond traditional credit cards. Under the updated Swedish framework overseen by **Spelinspektionen**, licensees and payment intermediaries are prohibited from processing gambling deposits funded by any form of credit—including **credit cards, revolving overdrafts or credit lines attached to payment apps, and third-party consumer credit facilities**.

**What operators must update in their cashier and support workflows:**

1. **8-Digit BIN & Funding-Source Enforcement:** Configure your payment gateway to reject any Visa or Mastercard transaction where the card funding attribute is `CREDIT`, `CHARGE`, or `DEFERRED_DEBIT`, mirroring Great Britain's LCCP Condition 6.1.2 controls.
2. **Instant Bank-to-Bank (A2A) & Swish Prioritization:** Route Swedish deposits through instant account-to-account bank transfers and **Swish** configured exclusively against verified debit/current bank balances.
3. **Support Macro Updates:** Update Swedish customer support macros (in native Swedish—see our [multilingual casino support guide](https://scaleavant.com/player-support/languages-by-market/)) so agents clearly explain why a credit-linked card or wallet was declined and guide the player to Swish or direct debit bank transfer.

## April 2026 Brief: What does full Visa VAMP enforcement mean for casino MIDs?

Effective **1 April 2026**, Visa's **Visa Acquirer Monitoring Program (VAMP)** replaces the legacy VFMP (fraud) and VDMP (dispute) programs with a single unified metric:

* **VAMP Ratio Formula:** `(TC40 Fraud Reports + TC15 Non-Fraud & Fraud Disputes) ÷ Settled Visa Card-Not-Present Transactions` (evaluated monthly once a merchant reaches the minimum volume threshold of 1,500 combined fraud and dispute cases).
* **Merchant Excessive Threshold:** **1.5% (150 bps)** effective 1 April 2026 (tightening from the transitional 2.2% threshold).
* **Acquirer Portfolio Thresholds:** **0.5% (50 bps) Above Standard** and **0.7% (70 bps) Excessive** across the acquirer's entire merchant book.

**What operators must update right now:**

* **Count TC40 + TC15 together:** Because a TC40 fraud notice that later turns into a chargeback can impact your ratio if not prevented before settlement, deploy pre-dispute rapid resolution tools and strict 3DS 2.2 policies. Model your exact exposure in our [chargeback and VAMP ratio calculator](https://scaleavant.com/tools/chargeback-ratio-calculator/).
* **Enforce the 20-retry rule:** Visa strictly prohibits exceeding **20 retry attempts on a declined card within a rolling 30-day window**—and Category 1 hard declines (such as stolen card `43` or invalid account `14`) must never be retried or cascaded. Check every code in our [orchestration and cascading decline guide](https://scaleavant.com/payments/orchestration-and-cascading/).

## April 2026 Brief: How does the UK DMCC Act 2024 change ADR complaint escalations?

From **6 April 2026**, the accreditation regime for Alternative Dispute Resolution (ADR) providers in Great Britain transitions to the framework established under the **Digital Markets, Competition and Consumers Act 2024 (DMCC Act)**, replacing the legacy UKGC-specific ADR approval list mechanics.

**What operators must update right now:**

* **Verify your ADR contract and T&C wording:** Ensure your appointed ADR body holds current statutory accreditation under the DMCC Act 2024 framework and remove outdated references to *"the UKGC-approved ADR list"* in your Terms & Conditions and final Stage-1 deadlock letters.
* **Enforce the 8-week statutory clock:** Under UKGC LCCP Social Responsibility Code 6.1.1, all formal player complaints must receive a final deadlock resolution within **8 weeks** of receipt before the player is signposted to free ADR. Review all 15 jurisdictional deadlines in our [complaints and ADR matrix](https://scaleavant.com/player-support/complaints-and-adr/).

## January 2026 & October 2025 Brief: UKGC 10× Bonus Wagering Cap and RTS 14B Reverse-Withdrawal Ban

---
*Maintained by ScaleAvant Research · Full interactive framework: [https://scaleavant.com/news/](https://scaleavant.com/news/)*