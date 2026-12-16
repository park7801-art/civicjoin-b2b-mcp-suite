# CivicJoin B2B KYB, SaaS Tech-Stack & Global Regulatory MCP Suite

Zero-key B2B corporate intelligence, bulk domain tech-stack enrichment, US SEC/FTC deal-flow, UCC-1 equipment lien, EU trade/privacy compliance, and US HHS ONC Clinical AI data tools built for **Claude, Cursor, VS Code, Clay, Make, n8n, and autonomous AI agents**.

All **20 limited-permission Actors** and **100 pre-configured task presets** run on [Apify Store (`apify.com/civicjoin`)](https://apify.com/civicjoin) with **Pay-Per-Event (PPE)** micro-billing (`$6.00–$20.00 / 1,000 records`), **20-row Free-tier previews**, **\$0 unchanged stateful delta monitoring**, and **No-Hit, No-Fee 360° Smart-Triage Waterfalls**—requiring zero third-party enterprise SaaS contracts or external API keys.

## Why Teams & AI Agents Use CivicJoin Instead of Legacy Data Subscriptions

| Capability | Legacy Enterprise Data SaaS | CivicJoin MCP & Pay-Per-Event Suite | 
| ----- | ----- | ----- | 
| **Fixed Monthly Seat Cost** | \$500–$2,500+/mo annual lock-in | **\$0/mo fixed cost** (strictly pay per delivered record) | 
| **External API Keys Required** | Separate vendor keys & quotas | **Zero external keys** (official public registries & live DNS) | 
| **Weekly Scheduled Monitoring** | Re-bills full list on every run | **\$0 per-item fee on unchanged rows** (`only_new_or_changed`) | 
| **AI Agent & IDE Integration** | Custom REST wrappers required | **Native Hosted OAuth MCP (`mcp.apify.com`) & Local `stdio`** | 
| **Security & Agentic Payments** | Full account credentials | **`LIMITED_PERMISSIONS` across all 20 Actors** (prepaid agent-token ready) | 

## Live Interactive 512K-State Playground & Automated CI/CD GitHub Action

- **Live Browser Sandbox (Zero Install)**: [**Launch the Interactive 4-Hub Deterministic Matrix Solver Playground (`GitHub Pages`)**](https://park7801-art.github.io/civicjoin-b2b-mcp-suite/)
- **Automated PR & Weekly Scheduled CI/CD Gate (`GitHub Marketplace Action`)**: Embed deterministic 16-gate statutory & vendor compliance checks directly into `.github/workflows/compliance-gate.yml` so every Pull Request and Monday security schedule emits a cryptographic **SHA-256 audit certificate**:

```yaml
name: Automated Statutory & Vendor Compliance Gate
on:
  pull_request:
  schedule:
    - cron: '0 8 * * 1'

jobs:
  deterministic_audit:
    runs-on: ubuntu-latest
    steps:
      - name: Run CivicJoin v6.0 Deterministic 16-Gate Solver
        uses: park7801-art/civicjoin-b2b-mcp-suite@v6.0.0
        with:
          apify_token: ${{ secrets.APIFY_TOKEN }}
          hub_domain: eu_security_18 # eu_security_18 | healthcare_onc_20 | sec_kyb_ma_17 | saas_ipaas_16
          solver_mode: combinatorial_stack_optimize
```

- **Turnkey n8n Weekly Automation Templates**: Import [`workflows/n8n_weekly_eu_onc_compliance_gate.json`](./workflows/n8n_weekly_eu_onc_compliance_gate.json) or [`workflows/n8n_weekly_sec_kyb_ma_monitor.json`](./workflows/n8n_weekly_sec_kyb_ma_monitor.json) into n8n Cloud or Self-Hosted for zero-code weekly compliance monitoring.

## Quickstart 1: Zero-Token OAuth MCP Setup (Cursor, Claude Code, VS Code)

Connect the **3 Master 360° Waterfall Hubs** plus dynamic discovery across all 20 CivicJoin registries via Apify's official Streamable HTTP MCP server. On first connection, your browser opens to approve OAuth access without storing raw tokens in plain text.

Save as `.cursor/mcp.json` (or your MCP client config):

```
{
  "mcpServers": {
    "civicjoin-b2b-suite": {
      "url": "https://mcp.apify.com?tools=actors,civicjoin/gong-amplitude-workato-revops-ipaas-partners,civicjoin/notion-clickup-asana-automation-agencies,civicjoin/braze-alloys-enterprise-martech-partners,civicjoin/us-onc-certified-health-it-ehr-vendors"
    }
  }
}


```

For headless autonomous agents using an Apify API token or spend-capped prepaid agentic token, pass the `Authorization` header:

```
{
  "mcpServers": {
    "civicjoin-b2b-suite": {
      "url": "https://mcp.apify.com?tools=actors,civicjoin/gong-amplitude-workato-revops-ipaas-partners,civicjoin/notion-clickup-asana-automation-agencies,civicjoin/braze-alloys-enterprise-martech-partners,civicjoin/us-onc-certified-health-it-ehr-vendors",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}


```

## Quickstart 2: Claude Desktop Local `stdio` Setup (`claude_desktop_config.json`)

Add the following block to your `claude_desktop_config.json` (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS or `%APPDATA%\Claude\claude_desktop_config.json` on Windows):

```
{
  "mcpServers": {
    "civicjoin-b2b-intelligence": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@latest",
        "--tools",
        "actors,civicjoin/gong-amplitude-workato-revops-ipaas-partners,civicjoin/notion-clickup-asana-automation-agencies,civicjoin/braze-alloys-enterprise-martech-partners,civicjoin/us-onc-certified-health-it-ehr-vendors"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}


```

## New in v6.0: Deterministic Neuro-Symbolic ONC HTI-1 & EU AI Act/NIS2 Matrix Solver

Replace multi-turn LLM compliance hallucination loops with **sub-150ms deterministic integer & bitwise verification** across **16 statutory gates** (`45 CFR § 170.315(b)(11)` Predictive Clinical DSI, `§ 170.315(g)(10)` Standardized FHIR R4, `EU AI Act Art. 15 & Art. 19`, `NIS2 Art. 21 & Art. 23`, `SOC 2 Type II`, `Zero-Retention`, `TLS 1.3`, and `Zero Open ONC-ACB Surveillance Review`)—emitting a cryptographic **SHA-256 deterministic audit certificate** on every solve.

Available natively on both [**Global Vendor Security, AI, Trade & Health Compliance API (#18)**](https://apify.com/civicjoin/braze-alloys-enterprise-martech-partners) and [**US HHS ONC Certified Health IT, Clinical AI & EHR API (#20)**](https://apify.com/civicjoin/us-onc-certified-health-it-ehr-vendors):

| Deterministic Solver Mode | Pay-Per-Event | Throughput & Statutory Scope | Output Artifact | 
| ----- | ----- | ----- | ----- | 
| `matrix_audit_single_batch` | **\$0.12** / 100 vendors | Bitwise 16-gate statutory evaluation + 16D coupled cybersecurity/subprocessor risk projection (`< 1 ms` per batch) | `DETERMINISTIC_COMPLIANCE_AUDIT_CERTIFICATE` + SHA-256 hash | 
| `combinatorial_stack_optimize` | **\$0.25** / solve | Exhaustive `80 x 80 x 80 = 512,000` multi-vendor stack optimization (Clinical DSI x FHIR Gateway x EU Security Processor) | `DETERMINISTIC_STACK_OPTIMIZATION_CERTIFICATE` + Global TCO minimum | 
| `includeRemediationDelta: true` | **+\$0.05** add-on | Exact counterfactual missing statutory clauses and minimum risk/budget remediation delta for disqualified vendors | `counterfactualRemediationDeltas` vector | 

Example MCP / API payload for 512,000-state compliant stack optimization:

```
{
  "mode": "combinatorial_stack_optimize",
  "requiredStatutoryGates": [
    "ONC_B11_SOURCE_ATTR",
    "ONC_B11_IRM_GOV",
    "ONC_G10_FHIR_API",
    "ONC_NO_OPEN_SURVEILLANCE",
    "EU_AI_ART15_ROBUST",
    "EU_AI_ART19_LOGS",
    "NIS2_ART21_SUPPLY",
    "NIS2_ART23_24H_SLA",
    "SEC_SOC2_TYPE2",
    "SEC_ZERO_RETENTION",
    "SEC_TLS13_HSTS"
  ],
  "maxStackAnnualTcoUsd": 240000,
  "coupledRiskCeiling": 12950
}

```

## The 3 Master 360° Smart-Triage Waterfall Hubs

Start with one of the three Master Hubs when enriching up to **5,000 corporate domains or legal entity names** in a single batch. Each Hub resolves primary DNS/KYB/GRC signals first and optionally fans out across matched specialist registries on a **No-Hit, No-Fee** basis.

| Hub | Master Actor & Store Link | Core Bulk Capability (Up to 5,000 Entities) | Downstream Waterfall Coverage | Base PPE | 
| ----- | ----- | ----- | ----- | ----- | 
| **Hub 1 (GTM & Tech Stack)** | [B2B Domain AI/SaaS Stack, RevOps & Partner Waterfall API](https://apify.com/civicjoin/gong-amplitude-workato-revops-ipaas-partners) | 24-signature AI/SaaS DNS footprint (OpenAI, Anthropic, Okta, Snowflake), MX/DMARC, ATS hiring & RevOps/iPaaS SIs | 8 partner registries (Snowflake/GCP, MuleSoft/Confluent, ServiceNow/Workday, Cyber ISVs, EU-US DPF, TikTok, Meta, LinkedIn/Reddit) | \$10.00 / 1k | 
| **Hub 2 (US Corporate KYB & Deal-Flow)** | [US Corporate KYB, M&A, SEC Liquidity & Lien Waterfall API](https://apify.com/civicjoin/notion-clickup-asana-automation-agencies) | Bulk SEC EDGAR 10-digit CIK & Ticker, 20-char GLEIF LEI, Jaro-Winkler fuzzy CRM legal-name join & WorkOS SIs | 6 financial registries (SEC S-4/DEFM14A M&A, SEC Form 144/13D, FTC HSR clearances, UCC-1 liens, ERISA 401k/health, EXIM trade finance) | \$10.00 / 1k | 
| **Hub 3 (Vendor GRC, Trade & Clinical AI)** | [Global Vendor Security, AI, Trade & Health Compliance API](https://apify.com/civicjoin/braze-alloys-enterprise-martech-partners) | RFC-9116 `security.txt` posture, DMARC enforcement, AI subprocessor DNS & composable CDP/MarTech ISVs | 4 regulatory registries (EU-US Data Privacy Framework, EU TRIS draft AI/tech laws, EU Access2Markets trade barriers, US HHS ONC Clinical AI/EHR) | \$10.00 / 1k | 

### One-Click Pre-Configured Hub Tasks

* **Clay Bulk Domain AI & SaaS DNS Tech-Stack Enricher**: [https://apify.com/civicjoin/gong-amplitude-workato-revops-ipaas-partners/examples/clay-bulk-domain-ai-saas-dns-tech-stack-enricher](https://apify.com/civicjoin/gong-amplitude-workato-revops-ipaas-partners/examples/clay-bulk-domain-ai-saas-dns-tech-stack-enricher)

* **Bulk US Corporate KYB (SEC Ticker, GLEIF LEI & DNS)**: [https://apify.com/civicjoin/notion-clickup-asana-automation-agencies/examples/bulk-us-corporate-kyb-sec-ticker-gleif-lei-dns](https://apify.com/civicjoin/notion-clickup-asana-automation-agencies/examples/bulk-us-corporate-kyb-sec-ticker-gleif-lei-dns)

* **Bulk Vendor GRC Audit (`security.txt`, DMARC & AI DNS)**: [https://apify.com/civicjoin/braze-alloys-enterprise-martech-partners/examples/bulk-vendor-grc-audit-security-txt-dmarc-ai-dns](https://apify.com/civicjoin/braze-alloys-enterprise-martech-partners/examples/bulk-vendor-grc-audit-security-txt-dmarc-ai-dns)

## Complete 20-Actor B2B & Regulatory Registry Catalog

Every Actor below is independently callable via Apify Store UI, REST API, Apify CLI, Python/JS SDK, or MCP (`civicjoin--<actor-slug>`):

| \# | Actor Title | Apify Store Slug & Link | Primary Billing Event | Base Price (/1k) | 
| ----- | ----- | ----- | ----- | ----- | 
| 01 | US Multi-State UCC-1 Equipment & Expiring Lien API | [civicjoin/us-ucc-equipment-lien-leads](https://apify.com/civicjoin/us-ucc-equipment-lien-leads) | `ucc-lead-record` | \$6.00 | 
| 02 | EU TRIS Draft Technical & AI Regulation Alert API | [civicjoin/eu-tris-regulatory-early-warning](https://apify.com/civicjoin/eu-tris-regulatory-early-warning) | `tris-regulation-record` | \$10.00 | 
| 03 | US Group Health & 401(k) Renewal & Broker Commission API | [civicjoin/us-erisa-schedule-a-renewal-leads](https://apify.com/civicjoin/us-erisa-schedule-a-renewal-leads) | `schedule-a-lead-record` | \$8.00 | 
| 04 | US EXIM Bank Trade Finance & Export Insurance Leads API | [civicjoin/us-exim-trade-finance-exporter-leads](https://apify.com/civicjoin/us-exim-trade-finance-exporter-leads) | `exim-lead-record` | \$8.00 | 
| 05 | EU Global Export Trade Barriers & Customs Alert API | [civicjoin/eu-access2markets-trade-barriers](https://apify.com/civicjoin/eu-access2markets-trade-barriers) | `trade-barrier-record` | \$10.00 | 
| 06 | US SEC Form S-4 & DEFM14A M&A Merger Deal-Flow API | [`civicjoin/us-sec-s4-defm14a-merger-proxy-dealflow`](https://apify.com/civicjoin/us-sec-s4-defm14a-merger-proxy-dealflow) | `sec-merger-record` | \$20.00 | 
| 07 | EU-US Data Privacy Framework Bulk SaaS Auditor API | [`civicjoin/eu-us-dpf-certified-saas-privacy-leads`](https://apify.com/civicjoin/eu-us-dpf-certified-saas-privacy-leads) | `dpf-company-record` | \$8.00 | 
| 08 | US SEC Form 144 Liquidity & 13D Activist Stakes API | [`civicjoin/us-sec-form-144-13d-liquidity-triggers`](https://apify.com/civicjoin/us-sec-form-144-13d-liquidity-triggers) | `sec-liquidity-record` | \$12.00 | 
| 09 | CrowdStrike, Palo Alto, Cloudflare & Okta Cyber ISVs | [`civicjoin/crowdstrike-paloalto-cloudflare-cyber-isvs`](https://apify.com/civicjoin/crowdstrike-paloalto-cloudflare-cyber-isvs) | `cyber-partner-record` | \$10.00 | 
| 10 | ServiceNow, Workday, Datadog & dbt Enterprise SIs API | [`civicjoin/servicenow-workday-datadog-enterprise-sis`](https://apify.com/civicjoin/servicenow-workday-datadog-enterprise-sis) | `enterprise-si-record` | \$10.00 | 
| 11 | US FTC HSR Early Termination M&A Clearances API | [civicjoin/us-ftc-hsr-ma-antitrust-clearances](https://apify.com/civicjoin/us-ftc-hsr-ma-antitrust-clearances) | `hsr-merger-record` | \$12.00 | 
| 12 | TikTok Marketing & TikTok Shop Partner Agencies API | [civicjoin/tiktok-marketing-shop-partner-agencies](https://apify.com/civicjoin/tiktok-marketing-shop-partner-agencies) | `tiktok-partner-record` | \$8.00 | 
| 13 | Meta Business Partner Badged Agencies & Messaging API | [civicjoin/meta-business-partner-agencies-directory](https://apify.com/civicjoin/meta-business-partner-agencies-directory) | `meta-partner-record` | \$8.00 | 
| 14 | LinkedIn, Pinterest & Reddit Certified Ad Agencies API | [civicjoin/linkedin-pinterest-reddit-b2b-ad-agencies](https://apify.com/civicjoin/linkedin-pinterest-reddit-b2b-ad-agencies) | `social-ad-agency-record` | \$8.00 | 
| 15 | Snowflake & Google Cloud AI/Data Partner SIs & ISVs API | [civicjoin/snowflake-gcp-ai-data-cloud-partners](https://apify.com/civicjoin/snowflake-gcp-ai-data-cloud-partners) | `cloud-partner-record` | \$7.00 | 
| 16 | B2B Domain AI/SaaS Stack, RevOps & Partner Waterfall API | [civicjoin/gong-amplitude-workato-revops-ipaas-partners](https://apify.com/civicjoin/gong-amplitude-workato-revops-ipaas-partners) | `revops-ipaas-record` | \$10.00 | 
| 17 | US Corporate KYB, M&A, SEC Liquidity & Lien Waterfall API | [civicjoin/notion-clickup-asana-automation-agencies](https://apify.com/civicjoin/notion-clickup-asana-automation-agencies) | `automation-agency-record` | \$10.00 | 
| 18 | Global Vendor Security, AI, Trade & Health Compliance API | [civicjoin/braze-alloys-enterprise-martech-partners](https://apify.com/civicjoin/braze-alloys-enterprise-martech-partners) | `braze-partner-record` | \$10.00 | 
| 19 | MuleSoft Anypoint & Confluent Streaming Connectors API | [civicjoin/mulesoft-confluent-enterprise-api-hub](https://apify.com/civicjoin/mulesoft-confluent-enterprise-api-hub) | `enterprise-connector-record` | \$9.00 | 
| 20 | US HHS ONC Certified Health IT, Clinical AI & EHR API | [civicjoin/us-onc-certified-health-it-ehr-vendors](https://apify.com/civicjoin/us-onc-certified-health-it-ehr-vendors) | `health-it-vendor-record` | \$12.00 | 

## Direct HTTP / Clay / n8n / Make Integration

Call any Actor synchronously in a single REST request and receive flat JSON items ready for Clay tables, HubSpot/Salesforce enrichment, or n8n HTTP Request nodes:

```
# Hub 1: Enrich corporate domains with 24-signature AI/SaaS DNS stack + ATS hiring signals
curl -s -X POST \
  "https://api.apify.com/v2/acts/civicjoin~gong-amplitude-workato-revops-ipaas-partners/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "bulk_domain_match",
    "domains": ["stripe.com", "snowflake.com", "cloudflare.com"],
    "enrichCorporateSignals": true,
    "generateGtmCrmPlaybook": true,
    "maxItems": 25
  }'


```

```
# Hub 2: Bulk US Corporate KYB (SEC CIK/Ticker + 20-char GLEIF LEI + M&A / UCC-1 Waterfall)
curl -s -X POST \
  "https://api.apify.com/v2/acts/civicjoin~notion-clickup-asana-automation-agencies/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "bulk_domain_match",
    "domains": ["microsoft.com", "caterpillar.com", "crowdstrike.com"],
    "enrichCorporateSignals": true,
    "enableCrossPortfolio360Audit": true,
    "maxItems": 25
  }'


```

## High-Value AI Agent Prompt Recipes

Once connected via MCP in Claude Desktop, Cursor, or Claude Code, run natural-language workflows directly:

1. **GTM Tech-Stack & Partner Triage**: *"Audit `stripe.com`, `datadoghq.com`, and `figma.com` using CivicJoin Hub 1 to detect their live AI/SaaS DNS stack, hiring ATS, and certified cloud/security SI overlap."*

2. **M&A, Liquidity & Lien Due Diligence**: *"Run CivicJoin Hub 2 with 360° cross-registry audit enabled on `caterpillar.com` and `cloudflare.com` to resolve SEC CIKs, GLEIF LEIs, recent Form S-4/144 filings, FTC HSR clearances, and UCC-1 equipment liens."*

3. **Third-Party Vendor GRC & GDPR Adequacy Check**: *"Use CivicJoin Hub 3 and the EU-US Data Privacy Framework Auditor to check `snowflake.com` and `braze.com` for active DPF certification, recertification deadlines, DMARC enforcement, and `security.txt` disclosure policies."*

4. **Healthcare Clinical AI Compliance**: *"Query CivicJoin Actor #20 (`us-onc-certified-health-it-ehr-vendors`) for EHR and health-tech vendors certified under US HHS ONC `§170.315(b)(11)` Clinical AI Decision Support Interventions."*

## Repository Files

* `README.md` — Full 20-Actor & 3-Master-Hub catalog, pricing, and integration guide

* `claude_desktop_config.json` — One-click Claude Desktop local `stdio` MCP configuration

* `.cursor/mcp.json` — Zero-token Streamable HTTP OAuth MCP configuration for Cursor & VS Code

* `configs/mcp_all_20_actors.json` — Complete 20-Actor explicit MCP server configuration

* `examples/clay_n8n_curl_examples.sh` — Executable REST cURL recipes for Clay, Make, and n8n

* `llms.txt` — Machine-readable manifest for AI crawlers and autonomous coding agents

## Publisher & License

Published and maintained by [**CivicJoin Data (`apify.com/civicjoin`)**](https://apify.com/civicjoin). Configuration templates and integration examples in this repository are released under the MIT License.