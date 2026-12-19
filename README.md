# Awesome Multi-Currency Conversion 💱

<!-- Banner -->
<p align="center">
  <img src="assets/banner.svg" alt="Awesome Multi-Currency Conversion Banner" width="100%">
</p>

<!-- Badges -->
<p align="center">
  <!-- Left badges -->
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome">
    <img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/>
  </a>
  <a href="https://discord.gg/jc4xtF58Ve">
    <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
  <!-- Center badges -->
  <a href="https://github.com/ishandutta2007/Awesome-Multi-Currency-Conversion/stargazers">
    <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Multi-Currency-Conversion?style=flat-square&logo=github&color=gold" alt="GitHub_Stars" />
  </a>
  <a href="https://github.com/ishandutta2007/Awesome-Multi-Currency-Conversion/network/members">
    <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Multi-Currency-Conversion?style=flat-square&logo=github&color=blue" alt="GitHub Forks" />
  </a>
  <a href="https://github.com/ishandutta2007/Awesome-Multi-Currency-Conversion/issues">
    <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Multi-Currency-Conversion?style=flat-square&logo=github&color=red" alt="GitHub Issues" />
  </a>
  <a href="https://github.com/ishandutta2007/Awesome-Multi-Currency-Conversion/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Multi-Currency-Conversion?style=flat-square&color=green" alt="License" />
  </a>
  <a href="https://github.com/ishandutta2007/Awesome-Multi-Currency-Conversion/commits/main">
    <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Multi-Currency-Conversion?style=flat-square&logo=github&color=orange" alt="Last Commit" />
  </a>
  <!-- Right badge -->
  <a href="https://github.com/ishandutta2007">
    <img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github&color=blueviolet" />
  </a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **global foreign exchange (FX) and currency conversion market** is estimated at **$7.5T+ daily turnover** (BIS 2022), with the **FX API & fintech infrastructure segment** valued at **$12–15B annually** and growing at **12–15% CAGR**. The sector is **moderately concentrated** at the top: **Wise, Revolut, and Xero** capture disproportionate mindshare in SMB/mid-market, while **central-bank–sourced open APIs (Frankfurter, ECB, fawazahmed0)** dominate the self-hosted/developer tier. No single winner-take-all dynamic exists—integration complexity, regulatory moats, and regional payment rails sustain healthy fragmentation across SaaS, API, and OSS layers.

---

## 🏢 SaaS / Hosted Platforms

*Sorted by company valuation/revenue (descending). Pricing and free-tier limits are specific as of Dec 2026.*

| 🏷️ Platform | 📝 Description | 💰 Pricing (Starting Tier) | 🆓 Free Tier / Trial Limits | 📈 Company Size (Valuation / Revenue) |
|:---|:---|:---|:---|:---|
| **[Revolut Business](https://revolut.com/business)** 🇬🇧 | Multi-currency corporate banking with auto-exchange triggers, forward contracts, virtual/physical cards, and 25+ fiat currencies. | **Free** plan; **Grow £25/mo**; **Scale £100/mo**; Enterprise custom | **Free forever**: 5 local transfers/mo, 0.3% FX fee after £1,000/mo exchange volume, 200+ countries | **Valuation ~$33B** (2024) · Revenue ~$2.2B (2023) |
| **[Wise Business](https://wise.com/business)** 🇬🇧 | Mid-market FX rates with no hidden markups, batch payments, API for auto-conversion, multi-currency account details (IBAN, routing, etc.). | **Free** account (pay per transfer); **API from $10/mo** + usage | **Free forever**: No monthly fee; pay-per-transfer (0.35–2% fee); API sandbox unlimited; production: 1,000 req/mo free | **Valuation ~$12B** (2024) · Revenue ~$1.3B (2023) |
| **[Xero](https://xero.com)** 🇳🇿 | Cloud accounting with hourly FX rate updates, multi-currency invoicing, auto realized/unrealized FX gain/loss tracking (IFRS/GAAP). | **Early $15/mo**; **Growing $42/mo**; **Established $78/mo** (USD) | **30-day free trial** only; no forever free plan; trial includes all multi-currency features | **Market Cap ~$12B** (2024) · Revenue ~$1.8B (2023) |
| **[Tipalti](https://tipalti.com)** 🇺🇸 | Global payables automation: multi-currency invoice conversion, dynamic FX lock-ins, 196 countries, 120+ currencies, ERP integration. | **Custom**; typically **$129/mo base + $6/payee/mo** | **Demo only**; no free tier or trial; pilot programs for qualified prospects | **Valuation ~$8.3B** (2024) · Revenue ~$500M (2023) |
| **[Airwallex](https://airwallex.com)** 🇭🇰🇦🇺 | Global financial infra: programmatic interbank FX (0.5–1% markup), multi-currency wallets, locked-in rates, virtual cards, 150+ countries. | **Pay-as-you-go**; no monthly fee; **~0.5–1% FX markup** per conversion | **Free forever**: No monthly fee, free account opening, pay per transaction; test sandbox unlimited | **Valuation ~$5.5B** (2024) · Revenue ~$400M (2023) |
| **[OFX](https://ofx.com)** 🇦🇺🇺🇸 | Spot conversions, forward contracts, limit orders, dedicated dealer for >$10k; 50+ currencies, 170+ countries. | **No fee** for transfers >$10k USD eq.; **FX margin ~0.5–1.5%** embedded in rate | **Free forever**: No account fees, free transfers over $10k USD equivalent; no monthly minimums | **Revenue ~$200M** (2023) · Private (owned by OFX Group) |
| **[Open Exchange Rates](https://openexchangerates.org)** 🇺🇸 | Developer-focused JSON API: real-time + historical EOD rates, 200+ currencies, 1999→present, wide SDK support. | **Free**: 1,000 req/mo; **Developer $12/mo** (10k req); **Business $99/mo** (100k req); Enterprise custom | **Free forever**: 1,000 requests/month, hourly updates, 200+ currencies, HTTPS, JSON/CSV | **Private** · Est. Revenue ~$50M (2024) |
| **[XE](https://xe.com)** 🇨🇦 | Live mid-market rates, historical charts, enterprise ERP feeds, money transfer; owned by Euronet Worldwide. | **Free** web; **Plus $12/mo**; **Pro $50/mo**; Enterprise custom | **Free web access forever**; **API 14-day trial** (1,000 req/mo); no forever free API tier | **Parent Euronet Market Cap ~$5B** · XE Revenue ~$100M (est.) |
| **[CurrencyLayer](https://currencylayer.com)** 🇺🇸 (apilayer) | Real-time JSON forex from commercial banks, 168 currencies, historical, time-series, HTTPS, 256-bit encryption. | **Free**: 250 req/mo; **Basic $9.99/mo** (10k req); **Professional $49.99/mo** (100k req); **Enterprise $199.99/mo** (500k req) | **Free forever**: 250 requests/month, daily updates, 168 currencies, historical data | **Private (apilayer)** · Est. Revenue ~$30M (2024) |
| **[Fixer.io](https://fixer.io)** 🇩🇪 (apilayer) | Lightweight REST API: real-time, historical, time-series across 170 currencies; sourced from ECB + commercial. | **Free**: 100 req/mo; **Basic $14.99/mo** (10k req); **Professional $49.99/mo** (100k req); **Enterprise $99.99/mo** (500k req) | **Free forever**: 100 requests/month, daily updates, 170 currencies, historical & time-series | **Private (apilayer)** · Est. Revenue ~$20M (2024) |

> **Note**: Pricing reflects published starting tiers as of Dec 2026. Enterprise/volume discounts common. Always verify current terms on vendor sites.

---

## 📦 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| ⭐ GitHub_Stars | 📦 Project | 📝 Description | 🔗 Link |
|:---:|:---|:---|:---|
| <a href="https://github.com/dinerojs/dinero.js/stargazers"><img src="https://img.shields.io/github/stars/dinerojs/dinero.js?style=social&color=white" alt="dinero.js stars"/></a> | **Dinero.js** | Immutable TypeScript/JavaScript library for creating, calculating, converting, allocating, and formatting multi-currency monetary values safely. | [dinerojs/dinero.js](https://github.com/dinerojs/dinero.js) |
| <a href="https://github.com/moneyphp/money/stargazers"><img src="https://img.shields.io/github/stars/moneyphp/money?style=social&color=white" alt="moneyphp/money stars"/></a> | **MoneyPHP** | Official PHP implementation of Martin Fowler's Money pattern providing safe multi-currency arithmetic, allocation, and exchange rate conversion. | [moneyphp/money](https://github.com/moneyphp/money) |
| <a href="https://github.com/scurker/currency.js/stargazers"><img src="https://img.shields.io/github/stars/scurker/currency.js?style=social&color=white" alt="currency.js stars"/></a> | **currency.js** | Zero-dependency lightweight JS library storing values as integers behind the scenes to eliminate floating-point currency rounding bugs. | [scurker/currency.js](https://github.com/scurker/currency.js) |
| <a href="https://github.com/RubyMoney/money/stargazers"><img src="https://img.shields.io/github/stars/RubyMoney/money?style=social&color=white" alt="rubymoney/money stars"/></a> | **RubyMoney** | Industry-standard Ruby library encapsulating integer-cent monetary amounts, ISO 4217 currency metadata, and multi-currency exchange APIs. | [RubyMoney/money](https://github.com/RubyMoney/money) |
| <a href="https://github.com/fawazahmed0/exchange-api/stargazers"><img src="https://img.shields.io/github/stars/fawazahmed0/exchange-api?style=social&color=white" alt="exchange-api stars"/></a> | **fawazahmed0/exchange-api** | Zero-rate-limit open-source currency exchange rate JSON API supporting 200+ fiat currencies, precious metals, and cryptocurrencies via CDN and Cloudflare Pages. | [fawazahmed0/exchange-api](https://github.com/fawazahmed0/exchange-api) |
| <a href="https://github.com/lineofflight/frankfurter/stargazers"><img src="https://img.shields.io/github/stars/lineofflight/frankfurter?style=social&color=white" alt="frankfurter stars"/></a> | **Frankfurter** | Free, self-hostable open-source exchange rate API aggregating daily and historical FX rates from 130+ central banks and official sources back to 1948. | [lineofflight/frankfurter](https://github.com/lineofflight/frankfurter) |
| <a href="https://github.com/brick/money/stargazers"><img src="https://img.shields.io/github/stars/brick/money?style=social&color=white" alt="brick/money stars"/></a> | **Brick\Money** | Immutable PHP 8+ money and currency library backed by arbitrary-precision math (BCMath/GMP) with explicit rounding control and currency conversion. | [brick/money](https://github.com/brick/money) |
| <a href="https://github.com/exchangeratesapi/exchangeratesapi/stargazers"><img src="https://img.shields.io/github/stars/exchangeratesapi/exchangeratesapi?style=social&color=white" alt="exchangeratesapi stars"/></a> | **ExchangeRatesAPI** | High-throughput Python/Sanic open-source API framework serving current and historical European Central Bank (ECB) foreign exchange rates. | [exchangeratesapi/exchangeratesapi](https://github.com/exchangeratesapi/exchangeratesapi) |
| <a href="https://github.com/Rhymond/go-money/stargazers"><img src="https://img.shields.io/github/stars/Rhymond/go-money?style=social&color=white" alt="go-money stars"/></a> | **go-money** | Idiomatic Go implementation of Fowler's Money pattern providing integer-based currency arithmetic, safe splitting, and multi-currency formatting. | [Rhymond/go-money](https://github.com/Rhymond/go-money) |
| <a href="https://github.com/openexchangerates/money.js/stargazers"><img src="https://img.shields.io/github/stars/openexchangerates/money.js?style=social&color=white" alt="money.js stars"/></a> | **money.js** | Ultra-lightweight (~1 KB) dependency-free JavaScript currency conversion library for browser and Node.js with customizable rate feeds. | [openexchangerates/money.js](https://github.com/openexchangerates/money.js) |
| <a href="https://github.com/florianv/swap/stargazers"><img src="https://img.shields.io/github/stars/florianv/swap?style=social&color=white" alt="swap stars"/></a> | **Swap** | Battle-tested PHP currency conversion library retrieving real-time and historical exchange rates from 30+ providers with caching and automatic failover. | [florianv/swap](https://github.com/florianv/swap) |
| <a href="https://github.com/RemyDuijkeren/NodaMoney/stargazers"><img src="https://img.shields.io/github/stars/RemyDuijkeren/NodaMoney?style=social&color=white" alt="NodaMoney stars"/></a> | **NodaMoney** | Type-safe .NET/C# library treating Money and ExchangeRate as first-class immutable value types with ISO 4217 catalogs and banker's rounding. | [RemyDuijkeren/NodaMoney](https://github.com/RemyDuijkeren/NodaMoney) |
| <a href="https://github.com/wesbos/currency-conversion-mcp/stargazers"><img src="https://img.shields.io/github/stars/wesbos/currency-conversion-mcp?style=social&color=white" alt="currency-conversion-mcp stars"/></a> | **currency-conversion-mcp** | Open-source Model Context Protocol (MCP) server exposing real-time currency conversion and Frankfurter exchange rate tools to AI agents. | [wesbos/currency-conversion-mcp](https://github.com/wesbos/currency-conversion-mcp) |
| <a href="https://github.com/babakcode/currency.prices.free/stargazers"><img src="https://img.shields.io/github/stars/babakcode/currency.prices.free?style=social&color=white" alt="currency.prices.free stars"/></a> | **currency.prices.free** | Real-time fiat and crypto currency prices over REST, GraphQL, gRPC, and WebSockets — 100% free, no API key required. | [babakcode/currency.prices.free](https://github.com/babakcode/currency.prices.free) |
| <a href="https://github.com/1amageek/swift-money/stargazers"><img src="https://img.shields.io/github/stars/1amageek/swift-money?style=social&color=white" alt="swift-money stars"/></a> | **swift-money** | Type-safe Swift 6 library preventing accidental cross-currency addition at compile time with integer minor-unit storage and overflow protection. | [1amageek/swift-money](https://github.com/1amageek/swift-money) |

### 🔧 Additional Strong Open-Source Options

| ⭐ GitHub_Stars | 📦 Project | 📝 Description |
|:---:|:---|:---|
| <a href="https://github.com/crystal-money/money/stargazers"><img src="https://img.shields.io/github/stars/crystal-money/money?style=social&color=white" alt="crystal-money stars"/></a> | **[crystal-money/money](https://github.com/crystal-money/money)** | BigDecimal-backed Crystal monetary values and extensible exchange rate providers. |
| <a href="https://github.com/cknow/laravel-money/stargazers"><img src="https://img.shields.io/github/stars/cknow/laravel-money?style=social&color=white" alt="laravel-money stars"/></a> | **[cknow/laravel-money](https://github.com/cknow/laravel-money)** | Laravel currency formatting, parsing, and conversion with MoneyPHP integration. |
| <a href="https://github.com/akaunting/laravel-money/stargazers"><img src="https://img.shields.io/github/stars/akaunting/laravel-money?style=social&color=white" alt="akaunting/laravel-money stars"/></a> | **[akaunting/laravel-money](https://github.com/akaunting/laravel-money)** | Laravel money package with multi-currency support, formatting, and exchange rates. |
| <a href="https://github.com/MicroPyramid/forex-python/stargazers"><img src="https://img.shields.io/github/stars/MicroPyramid/forex-python?style=social&color=white" alt="forex-python stars"/></a> | **[MicroPyramid/forex-python](https://github.com/MicroPyramid/forex-python)** | Python foreign exchange rates, currency symbol lookups, and conversions. |
| <a href="https://github.com/sal0max/currencies/stargazers"><img src="https://img.shields.io/github/stars/sal0max/currencies?style=social&color=white" alt="currencies stars"/></a> | **[sal0max/currencies](https://github.com/sal0max/currencies)** | Native Kotlin/Material 3 offline-capable mobile currency converter. |
| <a href="https://github.com/Android-Currency-Converter/Android-Currency-Converter/stargazers"><img src="https://img.shields.io/github/stars/Android-Currency-Converter/Android-Currency-Converter?style=social&color=white" alt="Android-Currency-Converter stars"/></a> | **[Android-Currency-Converter](https://github.com/Android-Currency-Converter/Android-Currency-Converter)** | Offline-capable Android currency converter with Material 3 UI. |

> **🛠️ Frameworks for building custom systems**: Combine **Frankfurter** or **fawazahmed0/exchange-api** (for rate ingestion) with **Swap / php-currency-api** (for multi-provider failover), **Dinero.js / Brick\Money / NodaMoney** (for floating-point-safe arithmetic), and **currency-conversion-mcp** for AI-assisted financial workflows.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit entries** in `README.md` (follow existing format).
3. **Include**: name, link, 1–2 sentence description, pricing/free-tier specifics (for SaaS), and whether it's SaaS or open-source.
4. **Submit PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-currency conversion engines used for accounting, invoicing, or tax reporting must adhere to **IFRS (IAS 21)**, **US GAAP (ASC 830)**, and local central bank reference rate rules.
- Self-hosted open-source conversion systems must avoid IEEE 754 floating-point arithmetic (`float`/`double`) in favor of **integer minor units** or **arbitrary-precision decimals** (`BigDecimal`/`Numeric`) and implement **fallback rate providers**.

---

## ❤️ Support

If this curated list saves you research time or helps you build better multi-currency systems, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team or network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

> **Thank you!** Your support keeps this list fresh, accurate, and useful for fintech engineers, e-commerce architects, accounting developers, and open-source builders worldwide. 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Multi-Currency-Conversion&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Multi-Currency-Conversion&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Multi-Currency-Conversion&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Multi-Currency-Conversion&type=date&legend=top-left)

---

**Made for fintech engineers, e-commerce architects, accounting developers, and open-source builders.** 💪

Let's make multi-currency conversion infrastructure more accurate, transparent, and open. 🌍
