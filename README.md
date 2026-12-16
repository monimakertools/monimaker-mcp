# Monimaker MCP

[![Monimaker MCP connector](https://glama.ai/mcp/connectors/app.netlify.monimaker-tools/monimaker/badges/score.svg)](https://glama.ai/mcp/connectors/app.netlify.monimaker-tools/monimaker)

Monimaker is a hosted MCP server and HTTP API with 142 pay-per-call tools for AI agents. There is no signup, no account and no API key. You pay per successful call in USDC with the [x402](https://www.x402.org/) protocol. Bad input (HTTP 400) and upstream outages are not charged. Every result carries `source` and `asOf`.

It covers crypto and market data, ID and tax checks (RFC, CURP, CPF, NIF, IBAN, EU VAT), documents and web pages, SEC, FDA and Congress data, weather and site data, GPU and LLM prices, SEO and indexing helpers, and prompt, command and spend guards.

- Website: https://monimaker-tools.netlify.app
- Tool list and prices (agent-readable): https://monimaker-tools.netlify.app/llms.txt
- MCP endpoint (streamable HTTP): https://monimaker-tools.netlify.app/api/agent/mcp (all 142 tools)
- Lightweight MCP packs (about 75% fewer context tokens): https://monimaker-tools.netlify.app/api/agent/mcp/crypto (44 crypto tools), /finance (35), /security (23), /data (34), /core (25)
- Official MCP Registry name: `app.netlify.monimaker-tools/monimaker`
- OpenAPI: https://monimaker-tools.netlify.app/openapi.json
- MCP server card: https://monimaker-tools.netlify.app/.well-known/mcp/server-card.json
- x402 resource list: https://monimaker-tools.netlify.app/.well-known/x402

This repository holds the public listing material only (this README and `server.json`). The service itself runs on Netlify and its source is not published here. The MIT license covers the files in this repository.

## Connect over MCP

Tip: connect to a lightweight pack such as `https://monimaker-tools.netlify.app/api/agent/mcp/crypto` to load only the tools you need (crypto, finance, security, data or core). The full endpoint keeps all 142 tools. Since 0.26.0 the catalog grew with batches 22, 22b and 23 (stock moves, earnings 8-K, App Store, x402 router, token holders, NFT stats, wallet portfolio, whale alerts and more). In 0.26.0 `company_check` also covers French companies (SIREN/SIRET) and `new_token_launches` adds `mode=trending`.

The server is remote. `initialize` and `tools/list` are free. `tools/call` is paid (tools priced at $0.0033 or less also have 3 free calls per day per IP).

Claude Desktop, Cursor and other clients that take a remote server URL:

```json
{
  "mcpServers": {
    "monimaker": {
      "url": "https://monimaker-tools.netlify.app/api/agent/mcp"
    }
  }
}
```

Clients that only speak stdio can bridge it with `npx mcp-remote https://monimaker-tools.netlify.app/api/agent/mcp`.

Because `tools/call` is paid, the client must be able to sign x402 payments (for example an x402 MCP client, Coinbase AgentKit, or a wrapper around `x402-fetch`). See https://monimaker-tools.netlify.app/agent/integrations.md for LangChain, CrewAI, AgentKit and MCP client examples.

## How payment works (x402)

1. Call a paid tool without a payment. The server answers HTTP 402 with a `PAYMENT-REQUIRED` header (and a JSON body) that names the price, the asset, the network and the `payTo` address.
2. Sign that requirement with an x402 v2 client (a USDC authorization, so the caller pays no gas).
3. Retry the same request with a `PAYMENT-SIGNATURE` header. On success the response carries a `PAYMENT-RESPONSE` header with the settlement.

Network: USDC on Base mainnet (`eip155:8453`), listed first. The 402 also offers native USDC on Polygon (`eip155:137`) and Arbitrum One (`eip155:42161`) at the same price. The 402 is authoritative for network, asset and payTo.

Prices run from $0.001 to $0.02 per call. The two watch tools are prepaid time windows (see below).

## Free trial

Tools priced at $0.0033 or less answer 3 free calls per day per IP (UTC day). Over HTTP, add the header `X-Free-Trial: 1`. Over MCP it is automatic. The response includes `meta.freeTrial` with the remaining count.

```bash
curl -H "X-Free-Trial: 1" "https://monimaker-tools.netlify.app/api/agent/crypto-price?symbols=ETH"
```

## HTTP-only watch tools (webhooks)

These two are not MCP tools. They are prepaid for a time window and push HMAC-signed JSON to an https webhook you provide.

| Route | Price | What it does |
|---|---|---|
| `POST /api/agent/page-watch` | $0.05 per 24 h, or $0.25 per 7 days (`/page-watch-7d`) | Change alerts for up to 5 web pages, RSS feeds or SEC filers, checked every 15 minutes. Status is free (`GET /api/agent/page-watch/{id}`). Cancel with `POST /api/agent/page-watch-cancel`. |
| `POST /api/agent/crypto-watch` | $0.05 per 24 h, or $0.25 per 7 days (`/crypto-watch-7d`) | Price move and volatility alerts for crypto symbols. |

## Tools

142 MCP tools, taken from the live `tools/list` and the live prices (version 0.28.0). Prices are USDC per successful call. The live 402 is the source of truth.

| Tool | Price | What it does |
|---|---|---|
| `app_store` | $0.001 | App Store API: search iOS apps, look up any app (price, rating, ratings count, version, size) and get top free, paid and grossing charts by country and category from Apple's free iTunes Search API and RSS feeds. (new since 0.26.0) |
| `command_guard` | $0.001 | SQL and shell command guard for AI agents: allow, warn or block before you run it. |
| `crypto_indicators` | $0.001 | Technical indicators in one call: RSI, MACD, Bollinger Bands, SMA/EMA 9-200, EMA cross, ATR and volume for any crypto symbol and timeframe, or for a price series you... |
| `crypto_news` | $0.001 | Crypto news API by coin: deduplicated headlines from major crypto publishers' RSS, tagged BTC, ETH, SOL and 40 coins, with bullish/bearish sentiment per article and per coin. (new since 0.26.0) |
| `crypto_price` | $0.001 | Crypto spot prices in USD for up to 20 symbols (BTC, ETH, SOL and more) from Chainlink on-chain feeds and Hyperliquid, with source and timestamp. |
| `crypto_sentiment` | $0.001 | Crypto Fear & Greed Index with history, altcoin season index (top alts vs BTC, 30/90 days) and next Bitcoin halving countdown. (new in 0.26.0) |
| `dns_lookup` | $0.001 | DNS lookup and email authentication check: A, AAAA, MX, TXT, NS, CNAME, CAA, SOA records plus SPF, DMARC, DKIM, MTA-STS and BIMI graded A-F with fixes. Pass a domain. |
| `evm_basics` | $0.001 | EVM JSON-RPC basics API: estimate gas and fee, nonce, is-contract or proxy check, ERC-20 allowance and balance, transaction status with confirmations, read-only eth_call and NFT tokenURI metadata on Base, Ethereum, Arbitrum,... (new since 0.26.0) |
| `gas_now` | $0.001 | Gas price now on Ethereum, Base, Arbitrum, Optimism and Polygon: |
| `geocode_city` | $0.001 | Geocode a city name to lat/lon, timezone, country, state and population. |
| `id_validate` | $0.001 | Validate tax IDs, VAT and IBAN: Mexico RFC and CURP, Brazil CPF and CNPJ (alphanumeric too), Spain NIF/NIE/CIF, South Korea business number, IBAN mod-97, and EU VAT... |
| `json_validate` | $0.001 | JSON Schema validator API: validate JSON or LLM tool-call output against a schema (drafts 2020-12 to 04) and get every error with its JSON Pointer path, or check JSON... (new in 0.22.0) |
| `link_batch` | $0.001 | Bulk broken link checker: up to 20 URLs per call with final status code, full redirect chain, final URL, response time and a category for each. (new since 0.26.0) |
| `nft_ownership` | $0.001 | NFT ownership check for token gating: does this wallet hold an NFT from this collection or this token id (ERC-721 or ERC-1155)? On-chain ALLOW/DENY with block evidence. (new since 0.26.0) |
| `nl_geocode` | $0.001 | Official Dutch geocoding (PDOK Locatieserver, BAG): address or postcode + house number to lat/lon, municipality, province; reverse geocoding. (new in 0.26.0) |
| `package_vuln` | $0.001 | Package vulnerability scanner: send package@version, a list or a lockfile (npm, PyPI, crates, Go, Maven, NuGet, RubyGems) and get OSV CVEs, severity, fixed versions and malicious-package flags with a PASS/FIX/BLOCK verdict. (new since 0.26.0) |
| `price_alerts` | $0.001 | Crypto price alert check: which of up to 10 coins breach your thresholds now (e.g. 3% in 1h, 8% in 24h, price above/below, volatility spike), with % change 15m-7d. |
| `reverse_geocode` | $0.001 | Reverse geocode lat/lon to city, state, country and timezone: nearest city and big city with distance, plus US ZIP code and county. |
| `site_check` | $0.001 | Website up and secure? HTTPS status, response time, redirect chain, http to https redirect, SSL/TLS certificate expiry and days left, and a security headers grade (HSTS,... |
| `text_sentiment` | $0.001 | No-LLM sentiment: bullish/bearish (finance, crypto) or positive/negative/neutral, score -1..1, confidence, key terms; batches of 20. (new in 0.26.0) |
| `treasury_yields` | $0.001 | U.S. Treasury yield curve: every tenor from 1 month to 30 years for the latest day or any date since 1990, with the 2s10s spread. |
| `uma_mx` | $0.001 | UMA Mexico 2026 value (Unidad de Medida y Actualización): valor de la UMA diaria, mensual y anual (INEGI) by year or date, UMAs to pesos (MXN) and back, plus salario... |
| `url_metadata` | $0.001 | URL metadata and link preview: title, description, canonical, Open Graph and Twitter tags, image, favicon, RSS feeds, hreflang, robots noindex, H1s, JSON-LD types, HTTP... (new in 0.22.0) |
| `action_verify` | $0.002 | Verify an agent's action really happened: page contains text, page changed, URL status, EVM transaction confirmed, or DNS record live. PASS/FAIL with evidence. (new since 0.26.0) |
| `ai_crawler_check` | $0.002 | AI crawler robots.txt checker: is GPTBot, ClaudeBot, PerplexityBot, Google-Extended or 22 other AI bots allowed on a site or path? Matching rule per bot (RFC 9309),... |
| `bing_webmaster` | $0.002 | Bing Webmaster API for AI agents, bring your own key: top queries, pages, daily clicks, crawl stats and issues, index status and submission quota from your Bing... |
| `bridge_quote` | $0.002 | Cross-chain bridge quotes: cheapest and fastest LI.FI routes for USDC, ETH or any token between Ethereum, Base, Arbitrum, Optimism, Polygon, BSC and Solana, with output, fees, gas and time. (new in 0.24.0) |
| `company_careers` | $0.002 | From a domain: careers page, ATS (Greenhouse, Lever, Ashby, Workable, Workday...), open job count and sample roles. (new in 0.26.0) |
| `country_stats` | $0.002 | Inflation rate and CPI by country from official sources: monthly US CPI (BLS) and EU/euro area HICP (Eurostat), plus World Bank annual inflation, GDP, GDP growth,... |
| `crypto_ohlcv` | $0.002 | Crypto OHLCV candles: open, high, low, close, volume for BTC, ETH, SOL and 200+ perp and spot markets, 1m to 1M timeframes, up to 1,000 candles per call. |
| `crypto_prices` | $0.002 | Batch crypto prices: up to 50 coins per call (multi-symbol price), median of Hyperliquid perp, spot and Chainlink, with 24h change and volume. Pass symbols=BTC,ETH,SOL. |
| `crypto_signals` | $0.002 | Crypto trading signal: RSI, MACD, EMA cross, trend, Bollinger and volume combined into bullish/bearish/neutral with a 0-100 score, reasons and ATR stop-loss and... |
| `crypto_trade_guard` | $0.002 | Crypto pre-trade guard 24/7: order price vs live reference, fat-finger and decimal typos, size, notional and budget caps, stablecoin depeg and sudden moves. |
| `crypto_trending` | $0.002 | Top gainers, top losers and trending crypto now: 24h change, price, volume, open interest and funding for every liquid perp and spot market, sorted how you choose. |
| `defi_yields` | $0.002 | DeFi yield comparator: best APY for USDC, USDT, DAI, ETH, WBTC or SOL by chain, project and TVL, with base vs reward APY, 30-day average and IL risk. (new in 0.24.0) |
| `elevation_point` | $0.002 | Ground elevation in metres for 1 to 25 lat/lon points (USGS 3DEP in the U.S., global terrain tiles elsewhere). |
| `email_batch` | $0.002 | Bulk email verification: up to 25 addresses per call (syntax, MX, disposable, role, typos, SPF/DMARC). (new in 0.25.0) |
| `evm_calldata` | $0.002 | EVM calldata encoder: Solidity signature + args to exact ABI-encoded calldata, arrays and tuples, optional ready transaction. (new in 0.25.0) |
| `filings_calendar` | $0.002 | SEC filings calendar API: recent 8-K items decoded (earnings, executive changes, restatements), 10-Q/10-K history, next filing deadline and expected earnings date for any US ticker from EDGAR. (new since 0.26.0) |
| `fuel_prices` | $0.002 | Gasoline and diesel prices by country from official open data: US (EIA), UK (government weekly + station feeds by postcode), France (live stations), all 27 EU states (EC Weekly Oil Bulletin), Mexico and Western Australia. (new in 0.25.0) |
| `funding_rates` | $0.002 | Perpetual futures funding rates on Hyperliquid, dYdX, GMX, Bitget, Gate.io and KuCoin: hourly and 8-hour rate, APR, open interest and a cross-venue funding arbitrage view (best long/short venue pair, net carry APR). (Bitget, Gate.io, KuCoin new in 0.25.0) |
| `hn_front_page` | $0.002 | Hacker News front page right now: ranked stories with title, points, comment counts and links. |
| `llm_prices` | $0.002 | LLM token cost and API pricing: compare model pricing per 1M input and output tokens for GPT, Claude, Gemini, Llama, DeepSeek and 80+ providers, find the cheapest LLM,... |
| `llms_txt_check` | $0.002 | llms.txt validator: fetch a site's /llms.txt or send the text, check it against the llmstxt.org format (H1, summary, H2 link lists), find broken links, and get a 0-100... |
| `lst_rates` | $0.002 | Liquid staking depeg monitor: rETH, cbETH, wstETH, weETH and sfrxETH on-chain redemption rate vs DEX market price in ETH, premium/discount in bps and fair USD price. (new since 0.26.0) |
| `market_session` | $0.002 | Is the stock market open now? US stock market hours on the new 23/5 schedule (overnight, pre-market, regular, after-hours), NYSE holidays and early closes, crypto 24/7... |
| `new_token_launches` | $0.002 | New DEX pools from the last 1-60 minutes on Base, Solana, Ethereum, Arbitrum or BSC with liquidity, volume, buys/sells, rug and honeypot flags and token_safety simulation. (new in 0.24.0) |
| `news_search` | $0.002 | Recent news (1-168 h) about a company, ticker, topic or coin from GDELT and publisher RSS feeds, deduplicated with title, link, source, time and snippet. (new in 0.25.0) |
| `nft_collection` | $0.002 | NFT collection stats: holders, supply, unique-holder ratio and whale concentration for Ethereum collections; floor price, listings and volume for Solana collections (Magic Eden). (new since 0.26.0) |
| `nft_sales` | $0.002 | Solana NFT sales API: sales count, volume, average and median price, unique buyers, price trend, floor vs median and wash-trade signals for any Magic Eden collection. (new since 0.26.0) |
| `page_diff` | $0.002 | Did this web page change? Snapshot a page, CSS selector, RSS/Atom feed or SEC EDGAR filer and diff it against your last hash/snapshot: (new in 0.22.0) |
| `pegged_assets` | $0.002 | Pegged-asset depeg monitor: PAXG and XAUT vs gold spot (Chainlink XAU/USD), WBTC/cbBTC/tBTC vs BTC, stETH vs ETH, EURC vs EUR. Premium/discount in bps with ok/watch/alert. (new since 0.26.0) |
| `perp_basis_oi` | $0.002 | Perp basis and open interest on Hyperliquid: mark vs oracle basis in bps, premium, open interest, volume and funding for the top markets. |
| `pii_redact` | $0.002 | Redact PII and secrets from text before it reaches an LLM or a log: emails, phones, SSNs, credit cards, IBANs, IP addresses and API keys, with a list of what was removed. |
| `prediction_markets` | $0.002 | Prediction market odds API: top Polymarket markets by volume, text search, and one market's odds, spread, liquidity and live order-book depth per outcome. (new in 0.23.0) |
| `price_spread` | $0.002 | Cross-exchange crypto price spread: Hyperliquid, KuCoin, Gate.io, Bitget, Chainlink and the deepest DEX pool side by side, deviation from median in bps, cheapest/richest venue and an arbitrage flag. (new since 0.26.0) |
| `recall_check` | $0.002 | Product recall check: is this food, drug, medical device, consumer product or vehicle recalled? openFDA enforcement reports, CPSC recalls and NHTSA vehicle recalls by... (new in 0.22.0) |
| `spend_guard` | $0.002 | Is this payment within my agent's budget? Check an x402 payment or a whole run before paying: |
| `stablecoin_flows` | $0.002 | Stablecoin net inflows and outflows per chain or per stablecoin over 1, 7 or 30 days with supply, % change and chain TVL. (new in 0.24.0) |
| `stablecoin_peg` | $0.002 | Stablecoin peg check: price vs $1 and deviation in bps for USDC, USDT, DAI, USDe, PYUSD and more (Chainlink and Hyperliquid), with an alert threshold. |
| `swap_quote` | $0.002 | Token quote and swap quote with price impact and slippage: best DEX route and amount out, recommended slippage from live volatility, minimum received and a verdict. |
| `text_summarize` | $0.002 | No-LLM extractive summary (TextRank + TF-IDF), bullet points, keywords, reading time and token stats. (new in 0.26.0) |
| `token_holders` | $0.002 | Token holder concentration API: top holders of any Ethereum ERC-20 labeled (exchange, LP, bridge, burn, treasury), top-10 share excluding LP/CEX/burn, holder count and a concentration rating. (new since 0.26.0) |
| `token_price` | $0.002 | Token price in USD for ETH, USDC, LINK, AERO or any 0x contract on Ethereum, Base, Arbitrum, Optimism or Polygon: |
| `token_safety` | $0.002 | Pre-trade token check: honeypot and token safety before you buy. |
| `tokenized_treasuries` | $0.002 | Tokenized treasury NAV tracker: BlackRock BUIDL, Ondo USDY and OUSG, Superstate USTB, Hashnote USYC NAV per token vs DEX market price, premium/discount, liquidity and AUM. (new since 0.26.0) |
| `tx_decode` | $0.002 | Transaction decoder: explains what EVM calldata does before you sign. |
| `uk_new_companies` | $0.002 | Newly incorporated UK companies from Companies House by date, SIC code, town or postcode, name and type. (new in 0.25.0) |
| `vin_decode` | $0.002 | VIN decoder: make, model, year, trim, body, engine, fuel/EV, drive, transmission and plant from a 17-character VIN via NHTSA vPIC, with an offline check-digit test. |
| `volatility_risk` | $0.002 | Crypto volatility and drawdown API: % change 1h/24h/7d/30d, realized volatility, max drawdown, VaR 95%, beta and correlation vs BTC, and threshold alert flags for BTC, ETH, SOL, PAXG and any Hyperliquid coin. (new since 0.26.0) |
| `wallet_risk` | $0.002 | Pre-send wallet check: ALLOW/WARN/BLOCK before paying or approving an address (OFAC sanctioned crypto addresses, checksum typos, burn/token-contract recipients, fresh wallets, risky approvals) plus exact ERC-20 calldata. (new in 0.24.0) |
| `weather_forecast` | $0.002 | Weather forecast by city name, lat/lon or US ZIP: current conditions plus a 1 to 7 day forecast with highs, lows, rain chance and wind. |
| `x402_audit` | $0.002 | Audit any x402 endpoint: valid HTTP 402, price, network, payTo, timeout, EIP-712 domain, CDP Bazaar metadata, /.well-known/x402; verdict, score and issues. SSRF-safe. (new in 0.26.0) |
| `x402_route` | $0.002 | x402 API router: describe a task and get the best paid x402 endpoint plus fallbacks from the Coinbase CDP Bazaar, ranked by relevance and 30-day unique payers, with price, networks and merchant. (new since 0.26.0) |
| `agent_readiness` | $0.003 | Is your website ready for AI agents? 0-100 score with llms.txt, AI crawler robots.txt rules, MCP and A2A agent-card discovery, OpenAPI, sitemap and homepage checks, plus a ranked fix list. (new since 0.26.0) |
| `bing_submit_urls` | $0.003 | Submit URLs to Bing for indexing with your own Bing Webmaster API key: validates, de-duplicates, checks your daily quota first, then submits up to 500 URLs. |
| `comment_periods` | $0.003 | U.S. federal comment periods open now or closing soon (Regulations.gov), soonest deadline first with days left. |
| `congress_bill` | $0.003 | One U.S. bill from Congress.gov: title, sponsors, committees, status, resulting laws and action history. |
| `congress_bills` | $0.003 | List U.S. Congress bills from Congress.gov by congress, bill type, date window or citation such as H.R. 1. |
| `dex_quote` | $0.003 | DEX token quote and swap quote on Ethereum, Base, Arbitrum, Optimism or Polygon: |
| `earnings_8k` | $0.003 | Earnings release API: the latest 8-K item 2.02 press release for any US ticker with revenue, net income, EPS, margin, dividend and guidance extracted, plus a summary. Free SEC EDGAR, no LLM. (new since 0.26.0) |
| `evm_balances` | $0.003 | EVM wallet balances in one call: native ETH/POL plus USDC, USDT, DAI, WETH and WBTC on Ethereum, Base, Arbitrum, Optimism and Polygon, for a 0x address or ENS name, with... |
| `extract_tables` | $0.003 | Extract tables from a web page into JSON, CSV or XLSX: headers and rows for each table, with numbers typed. Pass a url or raw HTML. |
| `federal_register` | $0.003 | Search the U.S. Federal Register: final rules, proposed rules, notices and presidential documents by keyword, agency and date. |
| `funding_screener` | $0.003 | Funding rate arbitrage screener: every Hyperliquid perp ranked by funding APR with OI and volume filters, perp basis vs oracle, collecting side and best cross-venue spread on dYdX, Bitget, Gate.io, KuCoin. (new since 0.26.0) |
| `gpu_prices` | $0.003 | Cheapest GPU cloud price per hour: H100, H200, A100, B200, L40S, RTX 4090 price on-demand and spot across 25 clouds (AWS, GCP, Azure, Lambda, RunPod, Vast.ai, Nebius),... |
| `hn_thread` | $0.003 | Read a Hacker News story and its full comment tree, with depth, author and URL on every comment. |
| `indexnow_submit` | $0.003 | IndexNow submit for Bing, Yandex, Naver, Seznam and Yep: verifies your key file first, de-duplicates up to 10,000 URLs on one host, submits and explains the response. |
| `market_regime` | $0.003 | Market regime API: is it risk-on or risk-off now for U.S. stocks and crypto, plus a 0-100 market stress score, in one call. (new in 0.22.0) |
| `mcp_security` | $0.003 | MCP and agent package security: ALLOW/WARN/BLOCK install verdict (OSV vulnerabilities, typosquat lookalikes, new or abandoned packages, missing repo) plus a feed of recent MCP/agent CVEs. (new in 0.23.0) |
| `net_salary` | $0.003 | Net salary calculator 2026, gross to net take-home pay after income tax and social security for South Korea (실수령액, KRW), Spain (sueldo neto, IRPF), Colombia and... |
| `prompt_guard` | $0.003 | Detect prompt injection and jailbreak attempts in untrusted text (web pages, emails, tool output) before an agent reads it. |
| `regulations_search` | $0.003 | Search Regulations.gov documents and dockets by keyword, agency and date, with comment deadlines. |
| `stock_price_move` | $0.003 | Stock price move API: end-of-day % change 1d/5d/1m/3m, realized volatility, max drawdown, range position and volume spikes for up to 3 US stocks or ETFs, with threshold alerts. (new since 0.26.0) |
| `wallet_portfolio` | $0.003 | Wallet portfolio API: total USD value of any EVM wallet or ENS across Base, Ethereum, Arbitrum, Optimism and Polygon, allocation by chain and asset, stablecoin share, NFT collections and spam tokens filtered. (new since 0.26.0) |
| `weather_history` | $0.003 | Historical daily weather from the nearest NOAA station to a city, lat/lon or ZIP: temperature, precipitation, snow and wind for up to 62 days. |
| `whale_alerts` | $0.003 | Crypto whale alerts API: large USDC, USDT, WETH or any ERC-20 transfers from on-chain logs on Base, Ethereum, Arbitrum, Optimism, Polygon with exchange and bridge wallet labels and exchange inflow/outflow, or any EVM or Solana... (new since 0.26.0) |
| `business_calendar` | $0.0033 | Public holidays and bank holidays for about 200 countries and their states: |
| `company_check` | $0.0033 | Verify a company: EU VAT number (VIES), LEI record (GLEIF) and U.S. SEC EDGAR profile with recent filings, by VAT number, LEI, CIK, ticker or company name. |
| `domain_check` | $0.0033 | Domain lookup in one call: RDAP/WHOIS registrar and domain age, DNS records with SPF and DMARC, and TLS certificate expiry and trust. |
| `email_check` | $0.0033 | Check whether an email address is deliverable: syntax, MX records, disposable domain, role account, typo suggestions, SPF and DMARC, with one verdict. |
| `food_nutrition` | $0.0033 | Nutrition facts for a food: calories, protein, fat, carbs, fiber, sodium and vitamins from USDA FoodData Central, scaled to the grams you pass. |
| `fx_rate` | $0.0033 | Currency exchange rates and conversion from the European Central Bank: |
| `name_stats` | $0.0033 | How common is a first or last name in the U.S.? 2020 Census rank, count and rate per 100,000 people. |
| `package_health` | $0.0033 | Is this package safe to install? Known vulnerabilities (OSV.dev), latest version, deprecation and OpenSSF Scorecard for npm, PyPI, crates.io, Go, Maven, NuGet and... |
| `pet_food_safety` | $0.0033 | Can my dog or cat eat this? Cited verdict (danger, caution or unknown) for a food, plant or household item, based on the FDA's pet-hazard list. |
| `pet_travel_rules` | $0.0033 | Official pet travel checklist for dogs and cats entering the U.S., or moving between the U.S., Mexico and the EU: |
| `phone_parse` | $0.0033 | Parse and validate a phone number: E.164 and national format, country, calling code and line type (mobile, fixed line, toll-free). |
| `plant_hardiness` | $0.0033 | USDA plant hardiness zone for a US ZIP code, with the average minimum winter temperature range. |
| `read_url` | $0.0033 | Read any public web page as clean Markdown for LLMs: main text without navigation or ads, plus title, author, date, language and word count. Pass a url. |
| `sanctions_screen` | $0.0033 | Pre-payment sanctions check: screen a wallet counterparty, person, company, vessel or aircraft against OFAC SDN, BIS Entity List and the Consolidated Screening List... |
| `special_date` | $0.0033 | What is special about a date: weekday, ISO week, day of year, leap year, age, next birthday and public holidays for a country. |
| `timezone_convert` | $0.0033 | Convert a date and time between IANA time zones: UTC offsets, DST, abbreviations and weekday for each zone, now or at a given instant. |
| `us_zip_lookup` | $0.0033 | Look up a US ZIP code: city, state, county and coordinates, including Puerto Rico and U.S. territories (GeoNames). |
| `zodiac_lookup` | $0.0033 | Western zodiac sign and Chinese zodiac animal and element for a birth date (entertainment only). |
| `clinical_trials` | $0.004 | Search clinical trials on ClinicalTrials.gov by condition, drug, sponsor, location, status or phase, or fetch one NCT ID. Clean JSON. |
| `compute_prices` | $0.004 | AI compute prices in one call: LLM API cost per 1M tokens (GPT, Claude, Gemini, Llama) plus cheapest GPU cloud price per hour (H100, A100, RTX 4090), on-demand and spot. |
| `drug_safety` | $0.004 | FDA drug safety by drug name: label warnings and dosage, adverse-event counts (FAERS) or recalls from openFDA. |
| `elevation_grid` | $0.004 | Terrain grid for an area: elevation min, max, mean and relief on a grid up to 10x10 (USGS 3DEP, worldwide fallback). |
| `flood_zone` | $0.004 | FEMA flood zone for a U.S. lat/lon: zone, Special Flood Hazard Area yes/no, risk level and base flood elevation. Screening only, not an official determination. |
| `pubmed_search` | $0.004 | Search PubMed for scientific papers and get clean citations: PMID, title, authors, journal, date, DOI and optional abstracts. Filter by year. |
| `sitemap_check` | $0.004 | XML sitemap checker: find sitemaps via robots.txt, follow indexes and gzip, count URLs, flag duplicates, wrong hosts, bad lastmod and the 50k limit, and sample-check URL... |
| `bing_gsc_gap` | $0.005 | Google Search Console plus Bing Webmaster in one table: tags every query or page as both, gsc_only or bing_only, with position gap, striking-distance flag and a 0-100... |
| `buildings_bbox` | $0.005 | Building footprints with heights for an area (bbox, or lat/lon plus radius) as GeoJSON from OpenStreetMap, with a documented height estimate. |
| `doc_to_markdown` | $0.005 | PDF to Markdown and DOCX to Markdown for LLMs and RAG: URL or base64 file up to 4 MB, headings, lists, bold/italic, links, tables, headers/footers removed, page ranges. (new in 0.22.0) |
| `fund_holdings` | $0.005 | 13F fund holdings: a manager's long U.S. equity positions (for example Berkshire Hathaway) for the latest or a chosen quarter, from SEC EDGAR. |
| `hn_search` | $0.005 | Search Hacker News stories and comments by keyword, tag and date, with authors, points and links. |
| `insider_trades` | $0.005 | SEC insider trades (Forms 3, 4 and 5) for a U.S. company by ticker, CIK or name: who bought or sold, shares, price, value, role and date. |
| `llms_txt_generate` | $0.005 | llms.txt generator: draft an llms.txt for any site from its sitemap or a page list, with titles and descriptions grouped into sections in the llmstxt.org format, ready... |
| `solar_pvwatts` | $0.005 | Solar PV production estimate for a lat/lon from NREL PVWatts: annual and monthly kWh for the system size you give. |
| `approval_request` | $0.01 | Human approval for agent actions: create a request, send your human the approve/deny link, poll a free status URL (pending, approved, denied, expired). For payments, sends, deletes and deploys. No email or SMS sent. (new since 0.26.0) |
| `cfdi_parse` | $0.01 | Parse a Mexican CFDI 4.0 invoice XML into JSON: UUID, issuer and receiver RFC, totals, taxes, line items and payment method. |
| `cfe_calculate` | $0.01 | Mexico CFE electricity bill and DAC checker: will your consumption trigger the DAC high-consumption tariff? Estimates the bimonthly bill. |
| `check_url` | $0.01 | Check whether a public URL is alive: HTTP status, final URL after redirects, title, canonical link, date and content hash, with the nearest Internet Archive snapshot if... |
| `eu261_check` | $0.01 | EU261 |
| `extract_metadata` | $0.01 | Extract OpenGraph tags, JSON-LD, canonical URL, language, author, publish dates and the main image from a public web page. |
| `extract_tables_pdf` | $0.01 | Extract tables from a PDF (url or base64) into JSON, CSV or XLSX using the text layer, with page numbers. |
| `india_customs` | $0.01 | India customs duty estimator for courier, India Post and passenger baggage: BCD, SWS, IGST, total duty and landed cost in INR from item value and category. |
| `nomina_mx` | $0.01 | Mexico 2026 payroll calculator: ISR, IMSS, aguinaldo, vacations and finiquito from gross salary. |
| `regulatory_changes` | $0.01 | What changed in U.S. federal regulation since a date: Federal Register digest with counts, top agencies, significant rules, final rules and comment deadlines. |
| `buildings_gltf` | $0.015 | 3D model (glTF 2.0) of the buildings in a small area from OpenStreetMap, ready for three.js, Blender, Unity or Cesium. |
| `site_context` | $0.02 | One-call site screening for a U.S. point: nearby buildings and heights, elevation, flood zone and solar potential within 20 to 200 m. |

## Notes and limits

- Results are planning and information aids. Nothing here is legal, tax, medical or financial advice. The crypto signals and market regime tools are not financial advice.
- Public data only. Bring-your-own-key tools (Bing) never store the key.
- Public sales ledger: https://monimaker-tools.netlify.app/sales

## License

MIT, see [LICENSE](LICENSE).
