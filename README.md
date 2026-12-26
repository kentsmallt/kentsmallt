# Hi, I'm Kent (@0xnut6) 👋

Ex-Acer **mobile phone firmware R&D engineer** (C / C++ / Java), now building **local-first merchant & developer tools**, **MIT open-source utilities**, **Pay-Per-Event Apify Actors (MCP-ready for AI Agents)**, and **Web3 / on-chain data tools**.

- **Flagship AI-Agent & Merchant Platform:** [marginlumen.com](https://marginlumen.com/) ([llms.txt](https://marginlumen.com/llms.txt) · [agent.json](https://marginlumen.com/.well-known/agent.json) · [openapi.json](https://marginlumen.com/openapi.json) · [Fixed-Price Services ($79/$99/$149)](https://marginlumen.com/services/) · [US/EU Tariff & CPSC Calculator](https://marginlumen.com/tariff-calculator/))
- **X:** [@0xnut6](https://x.com/0xnut6) · **Apify:** [apify.com/0xnut6](https://apify.com/0xnut6) · **Official Gumroad Store:** [nutty230.gumroad.com](https://nutty230.gumroad.com/)

🌏 Open to remote work & technical collaborations.

---

## Flagship Platform — MarginLumen (Built for Humans & AI Agents)

**[marginlumen.com](https://marginlumen.com/)** — Agent-first security posture auditing, e-commerce compliance, and cross-border margin intelligence with deterministic JSON schemas and pay-per-event execution.

- **Machine-Readable Discovery:** [`/llms.txt`](https://marginlumen.com/llms.txt) · [`/.well-known/agent.json`](https://marginlumen.com/.well-known/agent.json) · [`/openapi.json`](https://marginlumen.com/openapi.json)
- **Done-For-You Fixed-Price Services (24–48h, Pay After Scope Confirmation):** [marginlumen.com/services/](https://marginlumen.com/services/) — **$79** n8n Workflow Fix / 2-App Setup · **$99** 1,000-Lead Email DNS/MX/SPF/DMARC Hygiene Audit · **$149** Shopify True Net Margin + 3-Competitor Pricing Snapshot.
- **Live Execution Today:** Routes through our 5 public Pay-Per-Event Apify Actors below (with direct `/api/v1/*` Cloudflare Worker endpoints rolling out).

### Free Calculators & Self-Serve Kits

- **Free — [Shopify Net Profit & Fee Calculator](https://marginlumen.com/tools/shopify-net-profit-fee-calculator/):** payment, transaction and app fees vs. real net profit per order. Runs in the browser, no login.
- **Free — [Lemon Squeezy vs Paddle vs Dodo Fee Calculator](https://marginlumen.com/tools/lemon-squeezy-vs-paddle-vs-dodo-fee-calculator/):** compare merchant-of-record fees before Lemon Squeezy stops processing payments on 2027-03-31.
- **Free — [Lemon Squeezy to Paddle / Dodo migration kit (MIT)](https://github.com/kentsmallt/lemonsqueezy-to-paddle-dodo-kit):** audit CLI, webhook adapters and a license-key bridge that keeps existing key strings and activation limits. Guide: [marginlumen.com/migrate/lemon-squeezy](https://marginlumen.com/migrate/lemon-squeezy/).
- **$29 — [Lemon Squeezy Migration Pro Kit](https://nutty230.gumroad.com/l/lemon-squeezy-migration-pro-29):** dual-webhook router, Creem adapter, Postgres/Supabase bridge, fee calculator and cutover runbook on top of the free kit.
- **$149 — [Shopify Profit & Margin Audit](https://nutty230.gumroad.com/l/marginlumen-shopify-profit-audit-149):** SKU-level true net margin review with a 3-competitor pricing snapshot.

---

## 5 Public Pay-Per-Event Apify Actors (MCP-Ready for AI Agents)

Pay only for verified results (no monthly SaaS lock-in). Call directly from Claude, Cursor, Windsurf, LangChain, n8n, or any MCP client via Apify's hosted MCP server:

```text
https://mcp.apify.com?tools=0xnut6/apify-mcp-security-auditor,0xnut6/apify-ai-readiness-geo-auditor,0xnut6/apify-shopify-store-intel,0xnut6/apify-website-tech-contact-extractor,0xnut6/apify-email-mx-verifier
```

| Actor | What it returns (JSON) | Pay-Per-Event Price | Repo & 1-Click n8n |
|---|---|---|---|
| **[MCP Config Security Auditor](https://apify.com/0xnut6/apify-mcp-security-auditor)** | Tool poisoning, prompt injection, secret leaks & unpinned `npx` risks in `mcp.json` | **$0.0010** / `audit-result` | [GitHub](https://github.com/kentsmallt/apify-mcp-security-auditor) |
| **[AI Search & GEO Readiness Auditor](https://apify.com/0xnut6/apify-ai-readiness-geo-auditor)** | `llms.txt`, `robots.txt` AI-crawler rules, Schema JSON-LD & GEO score | **$0.0005** / `audit-result` | [GitHub](https://github.com/kentsmallt/apify-ai-readiness-geo-auditor) |
| **[Shopify Store Pricing & App Stack Intel](https://apify.com/0xnut6/apify-shopify-store-intel)** | Public Shopify catalog prices, discounts, variants & detected app stack | **$0.0010** / `extract-store` | [GitHub](https://github.com/kentsmallt/apify-shopify-store-intel) |
| **[Website Tech Stack & Contact Extractor](https://apify.com/0xnut6/apify-website-tech-contact-extractor)** | Zero-browser tech stack, pricing page signals & published contact emails | **$0.0010** / `extract-result` | [GitHub](https://github.com/kentsmallt/apify-website-tech-contact-extractor) |
| **[Bulk Email & Domain MX/SPF/DMARC Verifier](https://apify.com/0xnut6/apify-email-mx-verifier)** | MX, SPF, DMARC, disposable & role-account checks (no SMTP spam) | **$0.0005** / `verify-email` | [GitHub](https://github.com/kentsmallt/apify-email-mx-verifier) |

- **Free 1-Click n8n Automation Templates (MIT, v1.0.1):** [kentsmallt.github.io/apify-n8n-templates](https://kentsmallt.github.io/apify-n8n-templates/) · [GitHub Repo](https://github.com/kentsmallt/apify-n8n-templates)

---

## Live Digital Toolkits on Gumroad ([nutty230.gumroad.com](https://nutty230.gumroad.com/))

All official one-time-purchase Pro kits & lifetime extensions under my name (no recurring subscriptions):

### Newly Launched Flagships
| Product | Best For | Price | Checkout |
|---|---|---|---|
| **ShopSpy Shopify Inspector Pro** | 1-click Shopify store pricing, theme, app stack & margin research (Lifetime License) | **$19** | [Get ShopSpy Pro](https://nutty230.gumroad.com/l/shopspy-shopify-pro?utm_source=github&utm_medium=profile&utm_campaign=readme) |
| **CleanClip Markdown & Notion Clipper Pro** | Clean, distraction-free web-to-Markdown & Notion clipping (Lifetime License) | **$15** | [Get CleanClip Pro](https://nutty230.gumroad.com/l/cleanclip-notion-pro?utm_source=github&utm_medium=profile&utm_campaign=readme) |
| **ProLoop 30 Motion Pack** | 30 seamless 1080p commercial motion backgrounds for Shorts, Reels & decks | **$19 / $39** | [Get ProLoop 30](https://nutty230.gumroad.com/l/proloop-30-motion-pack?utm_source=github&utm_medium=profile&utm_campaign=readme) |

### E-Commerce, DevSecOps & Creator Pro Suites
| Product | What's Included | Price | Checkout |
|---|---|---|---|
| **All-Access AI DevSecOps Pro Bundle** | All 7 local-first AI security, MCP, CI & cost-audit suites (Save $124) | **$79** | [Get Bundle](https://nutty230.gumroad.com/l/ai-devsecops-pro-bundle?utm_source=github&utm_medium=profile&utm_campaign=readme) |
| **E-Commerce Profit & CRO Command Kit** | Shopify & DTC margin calculator, break-even ROAS & 40-point CRO scorecard | **$19** | [Get Kit](https://nutty230.gumroad.com/l/ecommerce-profit-cro-kit?utm_source=github&utm_medium=profile&utm_campaign=readme) |
| **PromptShield Kit v1.0** | Local AI Agent Tool-Call Firewall & OWASP LLM CI test suite | **$29 / $49** | [Get Kit](https://nutty230.gumroad.com/l/promptshield-kit) |
| **SecretSweep CI Kit v1.0** | Zero-dependency secret, API-key & PII leak scanner + Git history forensics | **$29 / $49** | [Get Kit](https://nutty230.gumroad.com/l/secretsweep-ci-kit?utm_source=github&utm_medium=profile&utm_campaign=readme) |
| **AgentCost Guard Kit** | Local token cost & prompt-cache audit for Claude Code and Codex CLI | **$19 / $39** | [Get Kit](https://nutty230.gumroad.com/l/agentcost-guard-kit) |
| **MCP Guard Kit** | Local MCP server security, tool-poisoning & secret-leak scanner | **$19 / $39** | [Get Kit](https://nutty230.gumroad.com/l/mcp-guard-kit) |
| **RulesGuard Kit** | AI coding rules, context-bloat & rule-poisoning linter | **$29 / $49** | [Get Kit](https://nutty230.gumroad.com/l/rulesguard-kit) |
| **ViralMotion Pro v1.0** | 30 seamless 9:16 60fps vertical creator B-roll loops + 20 mastered transition SFX | **$19 / $39** | [Get Pack](https://nutty230.gumroad.com/l/viralmotion-pro) |

---

## Free Local-First Browser Tools (Try Before You Pay — MIT, Zero Login)

- **[AI & Creator Micro-Tools Hub (16 Live Tools)](https://kentsmallt.github.io/ai-creator-tools/)** — Shopify margin & returns calculators, US/EU tariff & de minimis guides, Notion clipper alternative, Shorts safe-zone & CPS caption checkers, `llms.txt` generator, SPF/DMARC generator, subscription leak & debt payoff calculators ([Repo](https://github.com/kentsmallt/ai-creator-tools)).
- **[DevSecOps & AI Agent Kits Hub](https://kentsmallt.github.io/devsecops-kits/)** — Interactive browser-only MCP Config Auditor, Prompt Injection Tester, and Shopify Margin & Break-Even ROAS Calculator ([Repo](https://github.com/kentsmallt/devsecops-kits)).
- **[Apify n8n Automation Templates](https://kentsmallt.github.io/apify-n8n-templates/)** — 5 free, ready-to-import n8n JSON workflows wired to our 5 public Pay-Per-Event Apify Actors ([Repo](https://github.com/kentsmallt/apify-n8n-templates)).
- **[Shorts Studio MCP](https://kentsmallt.github.io/shorts-studio-mcp/)** — Local FFmpeg MCP server + CLI for YouTube Shorts, TikTok & Reels ([Repo](https://github.com/kentsmallt/shorts-studio-mcp)).

---

## Open-Source & Web3 Research Projects

| Project | What it does | Status |
|---|---|---|
| **[mcp-seal](https://github.com/kentsmallt/mcp-seal)** | Verifiable MCP tool-poisoning auditor with Arweave permanent attestation receipt | Live |
| **[promptshield-lite](https://github.com/kentsmallt/promptshield-lite)** | Zero-dependency Python 3.9+ AI Agent Tool-Call Firewall (OWASP LLM01/02/06) | Live |
| **[signbridge-studio](https://github.com/kentsmallt/signbridge-studio)** | Bidirectional ASL-to-subtitle workstation & accessible meeting studio | Live |
| **[postcheck](https://github.com/kentsmallt/postcheck)** | Pre-publish checker for social posts (length, duplicates, style rules) | Live |
| **[entropy-maker](https://github.com/kentsmallt/entropy-maker)** | Hyperliquid / Entropy maker toolkit (paper default; no wash / self-trade) | Live |
| **[cross-venue-arb](https://github.com/kentsmallt/cross-venue-arb)** | Cross-venue crypto price-spread / arb research toolkit (paper/dry-run default) | Live |
| **[alt-oi-signal](https://github.com/kentsmallt/alt-oi-signal)** | Open-interest signal research and backtesting on altcoin perpetuals | Live |
| **[dexscan](https://github.com/kentsmallt/dexscan)** | CLI that scans DEX Screener pairs for liquidity, 24h volume, vol/liq, age, and txns | Live |
| **[hl-funding-dashboard](https://github.com/kentsmallt/hl-funding-dashboard)** | Static Hyperliquid funding-rate dashboard: APR, OI, 7-day history, cross-venue alerts | Live |
| **[solidity-vesting](https://github.com/kentsmallt/solidity-vesting)** | Solidity token vesting vault with cliff, revocable schedules & Foundry fuzz tests | Live |

## Tech & Background

- **Background:** Ex-Acer mobile phone firmware R&D engineer (embedded C / C++ / Java)
- **Languages:** C, C++, Java, Python, JavaScript / TypeScript, Solidity
- **Focus:** Agent-ready Pay-Per-Event APIs (MCP / x402), local-first merchant & DevSecOps tooling, Web3 on-chain analytics

## Contact

- **X:** [@0xnut6](https://x.com/0xnut6)
- **GitHub:** [kentsmallt](https://github.com/kentsmallt)
- **Apify:** [apify.com/0xnut6](https://apify.com/0xnut6)
- **Gumroad:** [nutty230.gumroad.com](https://nutty230.gumroad.com/)
- **Email:** `0xnut6+github@mail.grokbot.com`

---

## 中文簡介

前 Acer 手機韌體研發工程師（C / C++ / Java），專注打造 **AI Agent 與電商／開發者可用的本地優先工具**（[marginlumen.com](https://marginlumen.com/)）、**Apify Pay-Per-Event MCP 自動化工具**、**MIT 開源專案**與 **Web3 鏈上數據分析**。在 X 經營 [@0xnut6](https://x.com/0xnut6)，官方一次買斷數位工具商店為 [nutty230.gumroad.com](https://nutty230.gumroad.com/)。
