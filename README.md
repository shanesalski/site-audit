# WCAG 2.2, AI Search (`llms.txt`) & Security Site Audit (`site-audit` MCP Server)

Audit any public URL for **WCAG 2.2 / EU EAA accessibility, AI search readiness (`llms.txt`, `robots.txt`, JSON-LD), HTTPS/TLS & security headers, and broken links** in a single call — built for AI agents over MCP (Claude, Cursor, ChatGPT) as well as REST APIs, n8n, Make, and Zapier.

```text
You send:     https://sidelineshift.com
You get back: overall_score: 88 (Grade B), 4 pillar scores,
              ai_bot_policy{}, tls{}, broken_links[], prioritized top_fixes[]
```

- **Built for AI agents and workflows:** Connect directly over Streamable HTTP MCP (`saucys/site-audit`) or run via REST API, n8n, Make, and Zapier.
- **Pay-per-event pricing:** Flat **$0.010 per audited URL** with no monthly subscription. Invalid, unreachable, or SSRF-blocked URLs are never charged.
- **Zero third-party LLM calls:** All HTML parsing, header checks, TLS inspection, link probing, and SSRF validation run deterministically inside a lightweight 512 MB container. Nothing is sent to an external AI provider.

## Key Features

- **WCAG 2.2 / EU EAA static accessibility checks:** Flags missing `<html lang>`, missing `<title>`, viewport zoom locks (`user-scalable=no` / `maximum-scale<2`), missing `<main>` landmark, images missing `alt` attributes, missing or multiple `<h1>` tags, skipped heading levels, unlabeled form controls, and empty or unlabeled links.
- **AI Search / GEO readiness:** Verifies `/llms.txt` availability at the site root, parses `/robots.txt` directives for major AI crawlers (`GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `CCBot`), validates Schema.org `application/ld+json` blocks, and checks canonical, meta description, and OpenGraph tags.
- **HTTPS, TLS & 6 core security headers:** Verifies HTTPS enforcement, TLS protocol version, certificate validity and days remaining until expiry, six security headers (`Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`), and `X-Powered-By` disclosure.
- **Broken links & redirect health:** Tracks redirect chains and probes up to 50 page links with SSRF-protected HEAD/GET requests to catch 4xx/5xx or unreachable links.
- **Prioritized fix list & grading:** Returns an `overall_score` (`0–100`), letter `grade` (`A–F`), per-pillar breakdowns, and severity-ranked `top_fixes[]` ready for developers, agencies, or AI coding agents to act on immediately.

### Audit Pillars

| Pillar Key | What It Checks |
| :--- | :--- |
| `wcag` | Static HTML accessibility (`lang`, `title`, viewport zoom, `<main>`, image `alt`, heading hierarchy, form labels, empty links) |
| `ai_search` | `/llms.txt`, `/robots.txt` AI crawler policy, JSON-LD structured data, canonical, meta description, OpenGraph |
| `security` | HTTPS, TLS validity & expiry, 6 core security headers, `X-Powered-By` leak |
| `links` | Redirect chain and up to 50 SSRF-safe link status checks (4xx/5xx/unreachable) |

Pass a custom `checks` array (for example, `["wcag", "security"]`) to run only the pillars you need.

## Verified Benchmarks & Live Testing

We publish both our deterministic rule suite and live public-site runs so you know exactly how the Actor performs and where static HTML checks stop.

### 1. Live Public-Site Stress Test

`sidelineshift.com` was verified live on **Apify Cloud (`saucys/site-audit`, Build `0.1.1`)** via the Standby MCP server. Five additional public reference sites were audited in parallel to verify scoring, link checking, and latency across diverse real-world HTML stacks (0 broken links across all 6 sites):

| Site | HTTP | Score (Grade) | WCAG | AI Search | Security | Links (Broken) | Environment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `sidelineshift.com` | 200 | **88 (B)** | 100 | 60 | 92 | 100 (0) | Apify Cloud Standby MCP (`249 ms` warm) |
| `www.w3.org` | 200 | **78 (C)** | 100 | 50 | 60 | 100 (0) | Live stress test (`2,395 ms`) |
| `www.python.org` | 200 | **77 (C)** | 96 | 70 | 43 | 100 (0) | Live stress test (`4,684 ms`) |
| `www.rfc-editor.org` | 200 | **70 (C)** | 100 | 60 | 20 | 100 (0) | Live stress test (`5,583 ms`) |
| `example.com` | 200 | **57 (F)** | 84 | 25 | 20 | 100 (0) | Live stress test (`704 ms`) |
| `httpbin.org/html` | 200 | **55 (F)** | 65 | 25 | 30 | 100 (0) | Live stress test (`765 ms`) |

*Live Apify Cloud performance (`saucys/site-audit`, 512 MB): **5.45 s** full Actor run (`0.000757 CU`, **76.0 MB** peak RAM) and **249 ms** warm Standby MCP `audit_url` call. TLS check on `sidelineshift.com` verified `TLSv1.3`, valid for **43 days** (expires `Feb  3 05:58:48 2027 GMT`). None of the 6 tested sites currently publish a root `/llms.txt` file.*

### 2. Core Deterministic Regression Suite

Evaluated across a labeled **20-case regression suite** covering WCAG 2.2, AI Search, Security Headers, and SSRF protection fixtures (10 / 10 automated unit tests passing):

| Metric | Result |
| :--- | :--- |
| True Positives / False Positives / False Negatives / True Negatives | 31 / 0 / 0 / 5 |
| Precision / Recall / Specificity | **100.0% / 100.0% / 100.0%** |
| F1 / F2 Score | **100.0% / 100.0%** |
| HTML / Header / SSRF Parse Latency (`p50` / `p95`) | **0.185 ms / 1.107 ms** |

*Scope note: Static rule checks measure HTML markup, HTTP headers, TLS metadata, and SSRF guards—not network latency or JavaScript-rendered DOM behavior. Static checks catch common WCAG 2.2 defects quickly, but do not replace manual accessibility audits or legal compliance certification.*

## Transparent Pay-Per-Event Pricing

| Event | Price (USD) | Billing Unit |
| :--- | :--- | :--- |
| `url-audited` | **$0.010** | Per successfully audited URL |
| `apify-actor-start` | **$0.00005 / GB** | Once per run start (~$0.000025 at default 512 MB memory) |

- **Zero charge on errors:** Invalid, unreachable, or SSRF-blocked URLs are not charged for `url-audited`.
- **Idempotency protection:** Pass `idempotency_key` to prevent duplicate charges on identical retries within 1 hour.
- **Hard budget cap:** Batch runs stop cleanly when your Apify spending limit (`event_charge_limit_reached`) is reached.

## Quickstart: Connect as an MCP Server (`saucys/site-audit`)

Point any Streamable HTTP MCP client (Claude, Cursor, ChatGPT) to the Standby endpoint:

```text
URL:    https://saucys--site-audit.apify.actor/mcp
Header: Authorization: Bearer <YOUR_APIFY_TOKEN>
```

Example MCP client JSON configuration:

```json
{
  "mcpServers": {
    "site-audit": {
      "url": "https://saucys--site-audit.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Exposed MCP Tools

| Tool | Primary Inputs | Description |
| :--- | :--- | :--- |
| `audit_url` | `url` | Audit a single public URL and return scored JSON + `top_fixes[]` |
| `audit_urls` | `urls` (up to 25) | Batch-audit up to 25 public URLs in a single call |

**Shared Audit Options:**

| Option | Values | Default |
| :--- | :--- | :--- |
| `checks` | Array of `wcag`, `ai_search`, `security`, `links` | All 4 pillars |
| `max_links_to_check` | `0` to `50` | `15` |
| `timeout_seconds` | HTTP request timeout in seconds | `15` |
| `idempotency_key` | Optional string preventing duplicate charges within 1 hour | None |

## Quickstart: REST API, n8n, Make & Zapier

Run the Actor via the Apify CLI (`apify call saucys/site-audit`) or REST API with a JSON payload:

```json
{
  "url": "https://sidelineshift.com",
  "checks": ["wcag", "ai_search", "security", "links"],
  "max_links_to_check": 10,
  "timeout_seconds": 15
}
```

### Example Output (Live Apify Cloud Result)

```json
{
  "url": "https://sidelineshift.com",
  "http_status": 200,
  "elapsed_ms": 249,
  "overall_score": 88,
  "grade": "B",
  "pillars": {
    "wcag": {
      "score": 100,
      "issues_count": 0
    },
    "ai_search": {
      "score": 60,
      "has_llms_txt": false,
      "jsonld_types": [],
      "ai_bot_policy": {
        "CCBot": "disallowed",
        "ClaudeBot": "disallowed",
        "Google-Extended": "disallowed",
        "GPTBot": "disallowed",
        "PerplexityBot": "allowed"
      }
    },
    "security": {
      "score": 92,
      "https": true,
      "tls": {
        "valid": true,
        "protocol": "TLSv1.3",
        "expires_at": "Feb  3 05:58:48 2027 GMT",
        "days_remaining": 43
      }
    },
    "links": {
      "score": 100,
      "checked_count": 10,
      "broken_count": 0
    }
  }
}
```

## Privacy, Security & Commercial Licensing

- **SSRF protection:** Blocks private, loopback, link-local, RFC1918, IPv6-mapped, and cloud-metadata IP ranges across up to 5 HTTP redirects, restricting outbound requests to ports `80` and `443`.
- **No-store HTTP responses:** Sets `Cache-Control: no-store` on all MCP responses and supports optional `ALLOWED_CLIENT_SECRET` auth for private deployments.
- **Commercial license audit:** All 6 direct runtime dependencies (`apify`, `mcp`, `beautifulsoup4`, `uvicorn`, `starlette`, `pydantic`) are permissive (`Apache-2.0`, `MIT`, `BSD-3-Clause`). Across all **62 transitive runtime packages** scanned, **61/62** are permissive (`MIT`, `MIT-0`, `Apache-2.0`, `BSD-3-Clause`, `PSF-2.0`), with **0** GPL/AGPL/LGPL/SSPL/BSL dependencies and **1** unmodified weak-copyleft CA bundle exception (`certifi==2026.11.20`, `MPL-2.0`).
- **Important limits:** Audits inspect static server-returned HTML and HTTP/TLS headers only; client-side JavaScript rendering (SPAs), authenticated dashboards, visual contrast, and screen-reader flows require headless browser or manual testing.
