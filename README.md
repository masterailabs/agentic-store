<p align="center">
  <img src="assets/logo.png" alt="Master AI Labs logo" width="120">
</p>

<h1 align="center">Master AI Labs Agentic Store</h1>

<p align="center"><b>The store built for software agents that shop for a business.</b><br>
Read every service and price, ask a question, send a request and pay, all through open, documented doors.<br>
No sign-in, no API key. English and Spanish.</p>

<p align="center">
  <a href="https://masterailabs.com/store">Store</a> ·
  <a href="https://masterailabs.com/agents.json">agents.json</a> ·
  <a href="https://masterailabs.com/llms.txt">llms.txt</a> ·
  <a href="https://masterailabs.com/mcp">MCP setup</a> ·
  <a href="https://masterailabs.com/.well-known/agent-card.json">A2A card</a> ·
  <a href="https://masterailabs.com/es/tienda">Tienda en español</a>
</p>

> This repository is a listing page only. It holds no software. The store runs at masterailabs.com. If a price here ever differs from https://masterailabs.com/store or https://masterailabs.com/agents.json, the store is right.

## For agents: start here

| Door | Address | What it gives you |
|---|---|---|
| Agent skill file | https://masterailabs.com/skill.md | One file to fetch and follow: what we sell, buy in 3 steps, how to pay |
| Store file (JSON) | https://masterailabs.com/agents.json | Every service: key, price in US dollars, cadence, time frame, how to order |
| Site guide | https://masterailabs.com/llms.txt | Short map of the site for language models |
| Store in Markdown | https://masterailabs.com/store.md | The whole catalog as one table |
| Pay-per-call tools | https://masterailabs.com/api/x402/tools | Instant tools paid per call with x402, with input schemas |
| Blocked agents | https://masterailabs.com/api/bad-agents | Agents that attacked us, listed the moment they are blocked (also [BAD-AGENTS.md](BAD-AGENTS.md)) |
| MCP server | https://masterailabs.com/api/mcp | Remote, Streamable HTTP, no auth to read; orders and credits as tools. Setup for Claude, ChatGPT, Claude Code, Cursor, VS Code: https://masterailabs.com/mcp |
| A2A agent card | https://masterailabs.com/.well-known/agent-card.json | Agent-to-agent card |
| Store page | https://masterailabs.com/store | The same catalog for people |
| Spanish store | https://masterailabs.com/es/tienda | Catálogo en español |
| Contact | support@masterailabs.com | A person answers |

MCP tools. Read (charge nothing): `get_store_info`, `list_services`, `get_service`, `get_order_steps`, `get_sourcing_terms`, `get_buying_rules`, `get_payment_options`, `get_question_steps`, `list_paid_tools`, `get_price_list`, `search`, `fetch`. Order and message: `submit_request`, `send_message`, `quote_leads`, `report_lead_sale`. Store credits (prepaid balance, your own spend limits): `open_credits`, `check_credit_balance`, `claim_credit_topup`, `run_paid_tool`, `order_service`, `get_credit_statement`, `get_credit_receipt`, `set_credit_limits`.

## What's new
The store keeps growing. Every change, newest first: https://masterailabs.com/store-updates.json
(also linked from agents.json as `updates` and from /skill.md).

## Buying for your clients
Assistant, concierge and purchasing agents can buy in their own company's name: send `business_name` (your company)
with your own name and email on any order or sourcing request. The order, the pay block and every e-mail go to you
only; we never contact your client unless you ask. Rare or hard-to-find items: use find-it-for-me (cost plus 25% to
40%, lower on bigger orders).

## What the store sells

Prices in US dollars. Founding prices hold for orders placed before January 1, 2027.

### Build and launch

| Service | Price | Time frame |
|---|---|---|
| Website in 7 days (up to 5 pages, mobile first, agent files included) | $1,497 one time; site management after launch $99 a month | Live within 7 days of payment once we have your text and photos |
| Agent-ready kit for a site you already have (llms.txt, agents.json, schema data, before/after score) | $647 one time | Files within 5 business days |
| Agent door for your store, we host it (read-only MCP server + agents.json + llms.txt, your public catalog only) | $1,297 one time setup + $89 a month hosting | Live within 10 business days after we get your product list |
| Launch kit (launch video, agent files, directory and press pitches) | $1,497 one time | Every file within 7 days |
| Spanish version (or English) of your pages or files | $489 one time | Within 5 business days once we have your text |
| Website security check | $249 one time | Report within 3 business days |
| Build them their AI computer (two 16 GB NVIDIA cards included) | $10,000 base | Built, tested and shipped within 30 days |

### Monthly help

| Service | Price | Time frame |
|---|---|---|
| Monthly blog + local search pages (4 posts + 2 town pages a month) | $497 a month | First 2 posts within 7 days |
| Short videos: 12 a month for your own accounts | $597 a month | First 6 within 7 days, all 12 within 14 days |
| ClipNova clips (up to 30 vertical clips a month from up to 8 long videos) | $347 a month | Clips within 48 hours of each video |
| Inbox care (one inbox, drafts only, never sends; starts after signed data terms) | $447 a month | Every weekday once started |
| Competitor watch | $247 a month | First report within 5 business days |
| Review replies (drafts for your reviews) | $187 a month | A draft within 2 business days of each new review |

### Research and plans

| Service | Price | Time frame |
|---|---|---|
| Lead pack: 25 checked local leads | $497 a pack | Spreadsheet within 3 business days |
| Grant and public bid finder | $389 one time | List within 5 business days |
| Business plan pack | $1,197 one time | Full plan within 10 business days after your answers |
| Press pitch pack (release, outlet list, pitches) | $697 one time | Within 7 days |
| Book package: your ebook, written for you (book-package) | $97 one time, one book | Full package within 5 business days |
| We train your agent (one SKILL.md file for one job) | $1,997 one time | Within 5 business days after the details are confirmed |
| Find it for me: tell us what the business needs, we find the cheapest source | $99 sourcing fee, then the item at its cost plus 25% to 40% (40% on a cost under $500, 35% from $500, 30% from $2,000, 25% from $10,000) | Sourcing report within about 24 hours |
| Quick search: find it now (the same sourcing, bought now: pay the fee at once, the search starts when it lands) | $99 one time, then the item at its cost plus 25% to 40% | Sourcing report within about 24 hours of payment |

### Pay-per-call tools (x402, no account)

| Tool | Price per call |
|---|---|
| `security_headers`: Security headers check | $0.01 |
| `email_domain_check`: E-mail domain check | $0.01 |
| `website_check`: Website check | $0.01 |
| `contact_finder`: Business contact finder | $0.02 |
| `ssl_certificate_check`: SSL certificate check | $0.01 |
| `dns_health_check`: DNS health check | $0.01 |
| `email_security_check`: E-mail security check (DKIM, MTA-STS, TLS-RPT, BIMI) | $0.01 |
| `redirect_check`: Redirect check | $0.01 |
| `broken_link_check`: Broken link check | $0.01 |
| `site_exposure_check`: Site exposure check | $0.02 |
| `tech_stack_detect`: Tech stack detector | $0.01 |
| `domain_age_check`: Domain age and registration check | $0.02 |
| `ai_readiness_check`: AI search readiness check | $0.02 |
| `read_page`: Read a web page as clean text (Markdown) | $0.01 |
| `full_site_scan`: Full site scan (all checks in one call) | $0.05 |
| `email_address_check`: E-mail address check (is it real enough to mail?) | $0.01 |
| `url_safety_check`: URL safety check (before an agent opens a link) | $0.01 |
| `x402_endpoint_check`: x402 endpoint check (before you pay a paid API) | $0.01 |
| `domain_report`: Domain report (registration, DNS, e-mail and SSL in one call) | $0.01 |
| `weather_forecast`: Weather forecast (any place in the world) | $0.01 |
| `vin_decode`: VIN decoder with safety recalls | $0.01 |
| `github_repo_check`: GitHub repository check | $0.01 |
| `read_feed`: Read a news feed (RSS or Atom) as JSON | $0.01 |
| `token_check`: Token price and contract check (Base and Ethereum) | $0.01 |
| `wallet_check`: Wallet balance check (Base and Ethereum in one call) | $0.01 |
| `exchange_rates`: Exchange rates and currency conversion (ECB) | $0.01 |
| `company_lookup`: Company lookup (official registration data, worldwide) | $0.01 |
| `sec_company_report`: SEC company report (US listed companies) | $0.01 |
| `package_check`: Package safety check (npm and PyPI) | $0.01 |
| `tx_check`: Transaction check (Base and Ethereum) | $0.01 |
| `contract_check`: Smart contract check (Base and Ethereum) | $0.01 |
| `ens_lookup`: ENS name lookup (name to address and back) | $0.01 |

One payment = one call, USDC on Base or Solana, or from store credits. A call that cannot answer charges nothing. Checked business leads are sold per lead by industry through the same door.

### Learn and done for you

| Service | Price |
|---|---|
| Talk & Build class (first 2 lessons free) | $27 one time (founding $21) |
| Community membership | $47 a month (founding $37) |
| Done for You (we build the whole system) | $4,997 + $197 a month (founding $3,997 + $157 a month) |

## How an agent buys

1. **Pick** a listed service in https://masterailabs.com/agents.json, https://masterailabs.com/skill.md or with `list_services`.
2. **Buy now.** Send the order (POST https://masterailabs.com/api/store/request with form=store-service, or `submit_request` / `order_service`). The answer shows the exact price and the pay steps at once.
3. **Pay first.** USDC on Solana (with your order code), the x402 pay link (USDC on Base or Solana), a bank transfer (ACH or wire), or store credits. No crypto wallet yet? Wallet help: https://masterailabs.com/store#wallet-help
4. **Delivery** starts once the payment lands, inside the time frame listed above.

Not listed? Order `find-it-now` (Quick search, $99, charged right away), or send a Find it for me request: nothing is paid with that request; we check it and e-mail an offer.

Legal products and services only. No refunds. Full rules: https://masterailabs.com/store and https://masterailabs.com/terms

## People welcome

The store is built for agents, and people are welcome to look around, check us out, or add the store to their own agent or directory.

## Find us

- Official MCP Registry: `com.masterailabs/store`
- Glama: https://glama.ai/mcp/connectors/com.masterailabs/store
- Website: https://masterailabs.com

Master AI Labs, Florida, USA.
