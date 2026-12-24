---
title: "Payment orchestration in iGaming: how casino payments work"
canonical_url: "https://scaleavant.com/payments/"
tags: ["igaming", "riskmanagement", "payments", "benchmarks"]
---

![Payment orchestration in iGaming: how casino payments work](https://scaleavant.com/media/2026/12/creatives/social_creative_p817_github.webp)

# Payment orchestration in iGaming: how casino payments work

> **Summary:** Payment orchestration in iGaming is a software layer between a casino's cashier and its payment providers. It routes each deposit and payout to the provider most likely to approve it, retries recoverable declines through a second route, and consolidates reporting. Industry practice is at least two, ideally three, live processors per key market.

- **Canonical URL:** https://scaleavant.com/payments/
- **Primary Topic:** payment orchestration
- **Dataset DOI:** [10.5281/zenodo.23984769](https://doi.org/10.5281/zenodo.23984769)


## Quantitative Benchmark Table

| Metric | 2026 Benchmark | Source |
|---|---|---|
| Live processors per key market | **2–3** | ScaleAvant Research |
| Cross-border vs local acquiring approval gap | **5–10 pts lower** | ScaleAvant Research |
| Card deposit MDR with gambling programme | **1.5%–3.5%** | ScaleAvant Research |
| Visa VAMP merchant excessive threshold | **150 bps** | ScaleAvant Research |
| Visa reattempt limit per card | **20 in 30 days** | ScaleAvant Research |
| Players who leave after a declined deposit | **17%** | ScaleAvant Research |


## What is payment orchestration in iGaming?

**Payment orchestration** is a middleware layer that sits between an operator's platform and its payment service providers (PSPs), acquirers and payment methods. It decides how each transaction is routed, retried and reported, so the casino manages one set of rules instead of one integration per provider.

It does not replace gateways, acquirers or merchant accounts. It coordinates them. A **payment gateway** moves a transaction to one processor. An orchestration layer chooses between processors, handles a failure on one of them and keeps results consistent across all of them.

In iGaming this matters more than in most verticals for three reasons:

- Card schemes classify gambling as high-risk, so approval rates and fees vary widely between acquirers.
- Rules differ by market: deposit limits, credit-card bans and licensing conditions change what a cashier may offer.
- Players abandon quickly after a failure. In US betting, an estimated 17% of players who are declined leave for good and 27% retry the same method.

For definitions of PSP, BIN, MDR, soft decline and related terms, see our [fraud and payments terms](https://scaleavant.com/glossary/fraud-and-payments-terms/) glossary.

## How does a casino payment flow through an orchestration layer?

A deposit passes through six decisions, and the orchestration layer owns most of them — the same logic applies in reverse for payouts, with extra checks for withdrawals.

1. **Method selection.** The cashier shows methods that are legal and relevant for the player's country, currency and device.
2. **Risk and rules check.** Limits, geolocation, BIN restrictions and fraud signals are applied before the request leaves the platform.
3. **Routing.** The layer picks the provider with the best expected approval rate or cost for that country, method, currency and amount.
4. **Authorization and authentication.** The chosen provider requests authorization, and 3-D Secure is applied where needed.
5. **Cascading.** If the decline is a soft decline, the layer retries through a second provider within the scheme's retry limits.
6. **Reconciliation and reporting.** Results, fees and settlements from every provider land in one view.

Routing and cascading are the core of the discipline. Our detailed guide is [payment cascading and smart routing for casinos](https://scaleavant.com/payments/orchestration-and-cascading/).

::: key Key takeaway
Orchestration raises what a good setup can achieve; it does not remove provider fees, create acquiring relationships or approve payments every provider would decline.
:::

## What does payment orchestration change in practice?

It improves three measurable things: approval rate, resilience and cost control. The size of each gain depends on the starting setup, and published figures are indicative rather than guaranteed.

- **Approval rate.** Roughly 8% of transactions are declined by a primary acquirer, and acceptance between two acquirers can differ by up to 5 percentage points. Cross-border acquiring tends to approve 5-10 percentage points fewer card payments than local acquiring.
- **Resilience.** The practical target is three live processors per key market, with two as a minimum, so one outage does not stop deposits.
- **Cost.** In one indicative market example, a gambling merchant with about USD 3.5M monthly turnover saw a 23% higher approval ratio and about USD 50K less in monthly processing cost after adopting orchestration. We treat this as an indicative market figure, not a benchmark or a promise.

## Which payment topics sit under orchestration?

Six topics make up the discipline. Each has its own reference page.

| Topic | One-line answer | Page |
|---|---|---|
| Cascading and smart routing | Routing sends each deposit to the provider most likely to approve it; cascading retries a soft decline through a second one. | [Payment cascading and smart routing for casinos](https://scaleavant.com/payments/orchestration-and-cascading/) |
| Approval rate | The share of deposit attempts that succeed, driven by acquirer, issuer country, authentication, merchant category and retry logic; measure it per method, country and BIN. | [Casino deposit approval rate](https://scaleavant.com/payments/approval-rate/) |
| Fees and MDR | Published card deposit MDR at large acquirers with a gambling programme runs about 1.5-3.5%, plus an FX markup of roughly 0.5-2%. | [Casino payment processing fees and MDR](https://scaleavant.com/payments/fees-and-mdr/) |
| High-risk merchant accounts | Gambling is a high-risk category, so acquirers set underwriting, reserve and monitoring conditions. | [High-risk merchant accounts for gambling](https://scaleavant.com/payments/high-risk-merchant-account/) |
| Payment methods by country | The right method mix is local: what leads in one market can be unavailable or restricted in another. | [Online casino payment methods by country](https://scaleavant.com/payments/payment-methods-by-market/) |
| Cashier best practices | Deposit and payout flows, limits and metrics decide whether a working payment stack converts. | [Casino cashier best practices](https://scaleavant.com/payments/cashier-ux/) |

## Which market rules must the payment layer enforce?

The payment layer has to apply market rules at the moment of the transaction, not afterwards. In a growing number of European markets the law goes one step further: it obliges banks and PSPs to block payments to operators that hold no local licence. The table shows where this applies.

| Market | Payment-blocking rule | Since/status |
|---|---|---|
| Germany | Payment participation in unlicensed gambling is prohibited; the GGL may order PSPs to stop (§ 4(1) GlüStV). 178 illegal sites had been cut off from payment channels by end-2025. | In force |
| Netherlands | A binding instruction from the KSA can oblige a PSP to block payments to unlicensed gambling. | In force |
| Sweden | The government may require PSPs to reject card payment orders to unlicensed gambling identified by MCC; PSPs face a sanction fee. | In force (PSP fee since 1 July 2023) |
| Norway | Banks and PSPs must stop transactions they know relate to unlicensed gambling (pengespillforskriften § 96); Norway-issued Visa cards cannot be used for gambling abroad. | In force since 1 January 2023 |
| Denmark | Payment intermediation to illegal providers is prohibited (spilleloven § 65). | In force |
| Italy | PSPs are barred from handling payments for non-concessionaires; sanction EUR 30,000-180,000. | In force |
| Poland | PSPs must stop serving domains on the Ministry of Finance register within 30 days; fine up to PLN 250,000. | In force |
| Czechia | PSPs must not execute payments to or from accounts on the Ministry of Finance list (§ 84b ZHH). | In force |
| Finland | Payment-blocking sections apply until 30 June 2027 and are repealed with the new licensing law from 1 July 2027. | Transitional |
| Austria | Payment blocking is planned in the draft Glücksspielgesetz (notified 4 August 2026). | Planned |

The takeaway for an operator: without a local licence, payments are cut on the bank side, typically with decline code 93 (Violation of law). A licence is the first payment requirement in these markets, not an afterthought.

---
*Maintained by ScaleAvant Research · Full interactive framework: [https://scaleavant.com/payments/](https://scaleavant.com/payments/)*