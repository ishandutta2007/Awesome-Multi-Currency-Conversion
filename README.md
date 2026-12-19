# Awesome-Multi-Currency-Conversion

# Top Multi-Currency Conversion Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Real-Time FX Rate APIs, Precision Monetary Arithmetic, Multi-Currency Conversion Engines & AI Agent FX Tools*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multi-Currency Conversion**. These tools provide real-time and historical foreign exchange (FX) rates, automated invoice and checkout currency conversion, realized/unrealized FX gain and loss tracking, and floating-point-safe monetary arithmetic libraries across 150+ global fiat and digital currencies.

**Examples** include Xero Currency Converter, Wise Business, XE, Open Exchange Rates, Fixer.io, CurrencyLayer, Airwallex, OFX, Revolut Business, and Tipalti (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted central bank exchange rate servers, zero-rate-limit JSON FX feeds, Martin Fowler Money pattern implementations (eliminating IEEE 754 floating-point rounding bugs), multi-provider FX rate wrappers, and MCP currency conversion servers — ideal for fintech developers, e-commerce engineers, and accounting system architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Xero Currency Converter](https://xero.com)**  
  Cloud accounting platform featuring automated hourly exchange rate updates, multi-currency invoicing, and automatic realized/unrealized FX gain and loss calculations.

- **[Wise Business](https://wise.com)**  
  International business account and API platform delivering mid-market exchange rates without hidden markups and instant multi-currency balance conversions.

- **[XE](https://xe.com)**  
  Global currency data API and foreign exchange transfer service providing live mid-market rates, historical FX charts, and enterprise ERP rate feeds.

- **[Open Exchange Rates](https://openexchangerates.org)**  
  Developer-focused JSON exchange rate API delivering real-time and historical end-of-day FX data across 200+ currencies with wide open-source SDK support.

- **[Fixer.io](https://fixer.io)**  
  Lightweight REST API powered by APILayer providing real-time, historical, and time-series currency conversion data across 170 world currencies.

- **[CurrencyLayer](https://currencylayer.com)**  
  Real-time JSON forex rate and currency conversion API sourced from commercial banks and financial data providers.

- **[Airwallex](https://airwallex.com)**  
  Global financial infrastructure platform offering programmatic interbank FX conversions, multi-currency wallets, and locked-in FX rate APIs.

- **[OFX](https://ofx.com)**  
  Global currency exchange and international payment provider offering spot conversions, forward exchange contracts, and limit orders for businesses.

- **[Revolut Business](https://revolut.com)**  
  Multi-currency corporate banking platform featuring automated auto-exchange triggers, forward contracts, and multi-currency card spending.

- **[Tipalti](https://tipalti.com)**  
  Global payables automation platform providing automated multi-currency invoice conversion, dynamic FX lock-ins, and cross-border supplier disbursements.

## Open-Source GitHub Projects

- **[Frankfurter](https://github.com/lineofflight/frankfurter)**  
  Free, self-hostable open-source exchange rate API aggregating daily and historical FX rates from 130+ central banks and official sources back to 1948.

- **[fawazahmed0/exchange-api](https://github.com/fawazahmed0/exchange-api)**  
  Zero-rate-limit open-source currency exchange rate JSON API supporting 200+ fiat currencies, precious metals, and cryptocurrencies via CDN and Cloudflare Pages.

- **[ExchangeRatesAPI (exchangeratesapi)](https://github.com/exchangeratesapi/exchangeratesapi)**  
  High-throughput Python/Sanic open-source API framework serving current and historical European Central Bank (ECB) foreign exchange rates.

- **[Dinero.js](https://github.com)**  
  Immutable TypeScript and JavaScript library for creating, calculating, converting, allocating, and formatting multi-currency monetary values safely.

- **[money.js](https://github.com/openexchangerates/money.js/)**  
  Ultra-lightweight (~1 KB) dependency-free JavaScript currency conversion library for browser and Node.js applications with customizable rate feeds.

- **[currency.js](https://github.com/scurker/currency.js/)**  
  Zero-dependency lightweight JavaScript library storing values as integers behind the scenes to eliminate floating-point currency rounding bugs.

- **[MoneyPHP (moneyphp/money)](https://github.com)**  
  Official PHP implementation of Martin Fowler's Money pattern providing safe multi-currency arithmetic, allocation, and exchange rate conversion.

- **[Brick\Money (brick/money)](https://github.com/brick/money)**  
  Immutable PHP 8+ money and currency library backed by arbitrary-precision math (`BCMath`/`GMP`) with explicit rounding control and currency conversion.

- **[Swap (florianv/swap)](https://github.com)**  
  Battle-tested PHP currency conversion library retrieving real-time and historical exchange rates from 30+ providers with caching and automatic failover.

- **[php-currency-api](https://github.com)**  
  Standardized fluent PHP 8 wrapper unifying Fixer.io, CurrencyLayer, Open Exchange Rates, Frankfurter, CurrencyAPI, and fastFOREX behind one interface.

- **[RubyMoney (RubyMoney/money)](https://github.com/rubymoney/money)**  
  Industry-standard Ruby library encapsulating integer-cent monetary amounts, ISO 4217 currency metadata, and multi-currency exchange APIs.

- **[NodaMoney](https://github.com/RemyDuijkeren/NodaMoney)**  
  Type-safe .NET/C# library treating Money and ExchangeRate as first-class immutable value types with ISO 4217 catalogs and banker's rounding.

- **[go-money (Rhymond/go-money)](https://github.com)**  
  Idiomatic Go implementation of Fowler's Money pattern providing integer-based currency arithmetic, safe splitting, and multi-currency formatting.

- **[MoneyKit (swift-money)](https://github.com/1amageek/swift-money)**  
  Type-safe Swift 6 library preventing accidental cross-currency addition at compile time with integer minor-unit storage and overflow protection.

- **[currency-conversion-mcp](https://github.com/wesbos/currency-conversion-mcp)**  
  Open-source Model Context Protocol (MCP) server exposing real-time currency conversion and Frankfurter exchange rate tools to AI agents.

- **[currency-api-dashboard](https://github.com)**  
  Self-hosted Laravel and JavaScript exchange rate dashboard featuring live market data, conversion calculators, and historical FX analytics.

- **[RatesAPI](https://github.com)**  
  Open-source forex conversion and exchange rate API service built for lightweight self-hosted currency conversion endpoints.

### Additional Strong Open-Source Options

- **[babakcode/currency.prices.free](https://github.com)** for real-time fiat and crypto currency prices over REST, GraphQL, gRPC, and WebSockets.
- **[crystal-money/money](https://crystal-money.github.io/money/)** for BigDecimal-backed Crystal monetary values and extensible exchange rate providers.
- **[cknow/laravel-money](https://github.com)** and **[akaunting/laravel-money](https://github.com)** for Laravel currency formatting, parsing, and conversion.
- **[MicroPyramid/forex-python](https://github.com)** for Python foreign exchange rates, currency symbol lookups, and conversions.
- **[sal0max/currencies](https://github.com)** and **[Android-Currency-Converter](https://github.com)** for native Kotlin/Material 3 offline-capable mobile currency converters.

**Frameworks for building custom systems**: Combine **Frankfurter** or **fawazahmed0/exchange-api** (for rate ingestion) with **Swap / php-currency-api** (for multi-provider failover), **Dinero.js / Brick\Money / NodaMoney** (for floating-point-safe arithmetic), and **currency-conversion-mcp** for AI-assisted financial workflows.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-currency conversion engines used for accounting, invoicing, or tax reporting must adhere to IFRS (IAS 21), US GAAP (ASC 830), and local central bank reference rate rules.
- Self-hosted open-source conversion systems must avoid IEEE 754 floating-point arithmetic (`float`/`double`) in favor of integer minor units or arbitrary-precision decimals (`BigDecimal`/`Numeric`) and implement fallback rate providers.

---

**Made for fintech engineers, e-commerce architects, accounting developers, and open-source builders.**  
Let's make multi-currency conversion infrastructure more accurate, transparent, and open.
