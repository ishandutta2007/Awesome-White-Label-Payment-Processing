![Awesome White-Label Payment Processing](./assets/banner.svg)

# 💳 Awesome White-Label Payment Processing

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-White-Label-Payment-Processing/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
<a href="https://github.com/ishandutta2007"><img alt="iGitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🚀 Top White-Label Payment Processing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on PayFac-as-a-Service, Embedded Payments & White-Label Payment Infrastructure*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **White-Label Payment Processing**. These tools let software platforms, marketplaces, and vertical SaaS companies embed payment acceptance, merchant onboarding, and payouts directly into their products—under their own brand, without becoming a registered payment facilitator or building card network relationships from scratch.

**Open-source emphasis**: True white-label payment facilitation (merchant onboarding, underwriting, fund custody, card network sponsorship) is a regulated financial activity that open-source projects rarely cover end-to-end. The open-source options listed here primarily address **payment orchestration**, **metering/billing**, and **core ledgering**—critical building blocks alongside a licensed PayFac partner.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global embedded payments market is estimated at **$38.8B–$51.2B** (2025–2026), with the dedicated white-label payment gateway segment valued at **~$3.02B in 2026**. The sector is **fragmented at the application and vertical SaaS layer** (thousands of ISVs and niche platforms embedding branded checkout), while remaining **concentrated at the underlying infrastructure layer**, where a handful of major PayFacs, acquiring networks, and sponsor banks (e.g., Stripe, Adyen, Worldpay) power most transactions behind the scenes.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Custom Connect](https://stripe.com/connect)** | Fully white-label option within Stripe Connect for platforms with significant engineering resources; flexible APIs for custom UIs, optional co-branded onboarding, and full control over payout timing and pricing. | `2.9% + $0.30/txn` + `$2/mo` per active account + `0.25% + $0.25/payout` | Free forever sandbox/test mode (unlimited test txns, no live processing) | ~$91.5B valuation (~$14B+ net revenue) |
| **[Adyen for Platforms](https://www.adyen.com/platform-payments)** | Embedded payments with a Managed model where Adyen takes on financial liability while the platform sets pricing and handles scheme liability. White-labeled end-to-end across 150+ countries. | Interchange++ starting at `0.60% + $0.13/txn` (`€0.11`); `$0/mo` base (min. monthly invoice applies) | Free forever test environment (sandbox API & dashboard, no live trial) | ~€45B+ market cap (€1T+ annual TPV) |
| **[NMI](https://www.nmi.com/who-we-serve/saas/)** | Modular payment platform for SaaS with white-label embedded payments, keeping the platform's brand front and center. Supports cards, wallets, bank payments, online/in-app/in-store channels. | `$10–$30/mo` gateway fee + `$0.05–$0.25/txn` (plus acquirer interchange) | Free forever developer sandbox; 30-day free trial on select VAS add-ons | Multi-billion PE-backed valuation ($100M+ est. revenue) |
| **[Stax Connect](https://staxpayments.com/stax-connect/)** | End-to-end payments stack for vertical SaaS with flexible merchant enrollment paths, built-in risk/underwriting, Tier 1 support option, and Level 1 PCI compliance. | Custom ISV rev-share; core Stax Pay starts at `$99/mo` (up to `$150k/yr` volume) | Free developer sandbox (no time-limited live free trial) | $1B valuation ($140M+ ARR) |
| **[Payrix (Worldpay)](https://resource.payrix.com/)** | PayFac-as-a-Service offered through Worldpay for Platforms. Partners can white-label the portal and API, customize fee structures, manage disputes, and configure funding. | Custom ISV rev-share on interchange-plus (sales-led, no public flat tier) | Free Payrix Pro sandbox (provisioned after sales scoping, no live trial) | $800M acquisition valuation (~$20M+ revenue at acquisition) |
| **[Finix](https://finix.com/)** | Full-stack payments platform enabling software platforms, banks, and acquirers to run their own branded payment facilitation programs with white-labeled onboarding and underwriting. | Starter from `$250/mo` (`<$1M/yr` vol) + `$0.08–$0.15/txn` + interchange | Free forever self-serve sandbox (instant signup, no live free trial) | ~$600M+ peak valuation (~$35M–$40M est. ARR) |
| **[Rainforest Pay](https://www.rainforestpay.com/)** | Fully white-labeled embeddable components for merchant onboarding, payments, reporting, and chargeback management. Supports card, ACH, Apple Pay, and card-present. | Interchange-plus starting at `0.30%` (`$0–$5M/mo` vol) + `$0.20–$0.30/txn` | Free developer sandbox (provisioned via onboarding, no live trial) | ~$315M valuation (Series B) |
| **[Forte (CSG)](https://support.forte.net/)** | Secure Web Pay Redirect integration lets merchants host and style their own payment forms while submitting transaction data securely to Forte's gateway. | Gateway/software from `$25/mo` + per-txn card/ACH fees | Free developer sandbox; 30-day test/sample trials via select partners | $85M acquisition by CSG Systems ($195B+ annual TPV) |
| **[Tilled](https://www.tilled.com/)** | PayFac-as-a-Service provider that pioneered the category; offers APIs, developer tools, and white-label solutions with transparent revenue sharing. | `$0/mo` upfront; `~2.27% + $0.15/txn` partner cost (up to `75%+` rev-share) | Free forever developer sandbox (unlimited test txns, no live trial) | ~$40M total funding (~$100M+ est. valuation) |
| **[Exact Payments](https://www.exactpayments.com/)** | Processor-agnostic PayFac-as-a-Service processing nearly 1 billion transactions annually across 10,000+ merchant clients. Acquired by Paynt in June 2025. | `$0/mo` upfront; interchange-plus rev-share (custom by TPV) | Free developer sandbox (sales-provisioned, no self-serve live trial) | ~$2.6M est. ARR ($130B+ annual TPV) |

## 🛠️ Open-Source GitHub Projects

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)** [![GitHub stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  Open-source payments orchestration platform (Rust-based) that unifies payments across providers, networks, and channels. Supports intelligent routing, retries, vaulting, and cost observability. Claims ~10K TPS capacity and PCI compliance.

- **[Lago](https://github.com/getlago/lago)** [![GitHub stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers)  
  Open-source metering and usage-based billing API designed for SaaS platforms and fintechs. Handles real-time event ingestion, complex pricing models, invoicing, and payment provider integrations.

- **[Kill Bill](https://github.com/killbill/killbill)** [![GitHub stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  Open-source subscription billing and payments platform with a plugin architecture for integrating multiple payment gateways, invoicing, and entitlement management.

- **[Apache Fineract](https://github.com/apache/fineract)** [![GitHub stars](https://img.shields.io/github/stars/apache/fineract?style=social&color=white)](https://github.com/apache/fineract/stargazers)  
  Open-source core banking platform providing reliable, scalable ledgering, account management, and financial transaction primitives for building custom payment and fintech infrastructure.

- **[Formance Ledger](https://github.com/formancehq/ledger)** [![GitHub stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)  
  Open-source programmable financial ledger for tracking multi-party money movement, split payouts, and reconciliation in embedded payment platforms and marketplaces.

**Frameworks for building custom systems**: **Hyperswitch** is the most directly relevant open-source project for the orchestration layer of a payment platform—it does not replace PayFac providers like Finix or Tilled, but it can sit alongside them or replace a proprietary routing layer. A realistic self-hosted architecture combines **Hyperswitch** (orchestration), **Formance Ledger** or **Apache Fineract** (ledgering), and **Lago** or **Kill Bill** (billing) with a licensed PayFac partner for underwriting, fund custody, and network sponsorship.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical distinction**: White-label PayFac-as-a-Service providers (Finix, Tilled, Payrix, etc.) handle regulated activities including merchant underwriting, KYC/AML, fund custody, and card network sponsorship. Open-source projects listed here address **payment orchestration, billing, and ledgering** and do not replace these regulated functions.
- SaaS platforms listed have their own pricing structures (per-transaction, per-active-user, or revenue-share based) and may require contracts with minimum volume commitments—verify current terms before committing.
- This list does not constitute financial, legal, or compliance advice; evaluate tools against your organization's regulatory obligations and card network rules.

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-White-Label-Payment-Processing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-White-Label-Payment-Processing&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome White-Label Payment Processing**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new platforms or updates
- 📢 **Sharing** it with your team and community

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and open-source work!

---

**Made for platform engineers, product leads at vertical SaaS companies, and developers evaluating embedded payment infrastructure.**  
Let's make white-label payment processing more transparent, interoperable, and realistically scoped.
