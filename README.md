# DomainPosture MCP Server & API — Passive Vendor Domain Security Posture: SPF, DKIM, DMARC, MTA-STS, DNSSEC, TLS & HTTP Security Headers

**Run passive, read-only third-party vendor domain security audits across five pillars — email authentication (MX, SPF, DKIM selectors, DMARC, BIMI, MTA-STS), TLS transport, HTTP security headers (HSTS, CSP, X-Frame-Options and more), DNS infrastructure (DNSSEC, CAA, dangling records) and security governance (RFC 9116 security.txt) — returning a 0–100 score, letter grade, risk tier and prioritized remediations, with strict SSRF guards and a batch endpoint that accepts exactly 1 domain per request. Remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server and REST API by [Orbitech LLC](https://orbitechllc.com).**

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-6E56CF)](https://api.orbitechllc.com/mcp/domain-posture)
[![Registry](https://img.shields.io/badge/MCP%20Registry-com.orbitechllc%2Fdomain-posture-0A7EA4)](https://api.orbitechllc.com/.well-known/mcp/domain-posture.json)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539)](https://api.orbitechllc.com/v1/domain-posture/openapi.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

| | |
|---|---|
| 🌐 Product & pricing | https://api.orbitechllc.com/domain-posture |
| 🔌 MCP endpoint (Streamable HTTP) | `https://api.orbitechllc.com/mcp/domain-posture` |
| 📄 OpenAPI 3.1 | https://api.orbitechllc.com/v1/domain-posture/openapi.json |
| 🗂️ MCP `server.json` | https://api.orbitechllc.com/.well-known/mcp/domain-posture.json |
| 🏢 Vendor | Orbitech LLC · https://orbitechllc.com |

## Why DomainPosture

Third-party risk reviews often rely on questionnaires, while the externally observable security posture of a vendor's domain — whether it can be spoofed, whether HTTPS is enforced, whether security headers and DNSSEC are in place — can be measured directly and repeatedly. DomainPosture gives TPRM, vendor-risk, security and procurement teams — and the AI agents working for them — one deterministic API to:

- **Score a vendor domain across five pillars.** `domain_assess` performs passive checks only (public DNS lookups and ordinary HTTP(S) requests, no scanning or exploitation) and returns pillar scores, an overall 0–100 score, an A+ to F grade, a risk tier (`LOW` / `MODERATE` / `ELEVATED` / `HIGH`), detailed findings and severity-ranked remediations.
- **Audit email anti-spoofing.** `domain_email_auth` inspects MX records and mail provider, SPF (including the RFC 7208 10-DNS-lookup limit and multiple-record errors), DMARC policy, subdomain policy and reporting, common DKIM selectors, the MTA-STS policy file and BIMI.
- **Audit transport and browser security.** `domain_headers` checks HTTPS reachability, HTTP-to-HTTPS redirects, TLS certificate validity, HSTS, Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy and cookie flags.
- **Triage vendor portfolios.** `domain_batch` accepts exactly 1 domain per request and returns the result for that domain (1 credit per domain). To check several domains, send one request per domain.

**DKIM coverage.** DKIM is checked against a list of known selectors, so a custom selector may be missed.

**Incomplete checks.** An incomplete check returns HTTP 503 with no score or grade. Prepaid credits aren't used for an incomplete check.

Every outbound request passes strict SSRF protection: IP literals, private, loopback, link-local and reserved addresses, and obfuscated hosts are rejected, and redirects are re-validated hop by hop.


## MCP tools

| MCP tool | REST endpoint | Credits | What it does |
|---|---|---|---|
| `domain_assess` | `POST /v1/domain-posture/assess` | 1 | Full passive 5-pillar vendor domain security audit with 0–100 score, grade, risk tier and remediations. Body: `{"domain": "cloudflare.com", "includeSecurityTxt"?: true, "includeSitemap"?: true}`. |
| `domain_email_auth` | `POST /v1/domain-posture/email-auth` | 1 | Audit MX, SPF, DMARC, DKIM selectors, MTA-STS policy and BIMI. Body: `{"domain": "example.com"}`. |
| `domain_headers` | `POST /v1/domain-posture/headers` | 1 | Audit TLS transport, HTTP-to-HTTPS redirect, HSTS, CSP and HTTP security headers. Body: `{"domain": "cloudflare.com"}`. |
| `domain_batch` | `POST /v1/domain-posture/batch` | 1 per domain | Triage exactly 1 domain per request. Body: `{"domains": ["cloudflare.com"]}`. For multiple domains, send one request per domain. |

### Sample outputs

The files in [examples/](examples/) were produced by the production DomainPosture engine (read-only copy) from live public DNS and HTTP(S) observations of the named public domains at generation time (Dec 20, 2026, ~09:21 ET); domain configurations change over time. No paid API key was used to replay them through the live REST endpoint; the live API returns the same engine output wrapped by the gateway.

| File | Contents |
|---|---|
| [examples/assess-cloudflare-response.json](examples/assess-cloudflare-response.json) | `domain_assess` — `cloudflare.com`: 95/100, grade A+, `LOW` risk, 2 minor remediations |
| [examples/assess-example-com-weak-posture-response.json](examples/assess-example-com-weak-posture-response.json) | `domain_assess` — `example.com`: 54/100, grade D, `ELEVATED` risk, 11 remediations (missing CSP, HSTS, CAA, clickjacking protection, …) |
| [examples/email-auth-example-com-response.json](examples/email-auth-example-com-response.json) | `domain_email_auth` — `example.com` email authentication details (null MX, SPF `-all`, DMARC `reject`, DKIM selectors checked) |
| [examples/headers-cloudflare-response.json](examples/headers-cloudflare-response.json) | `domain_headers` — `cloudflare.com` TLS transport and HTTP security headers |
| [examples/batch-request.json](examples/batch-request.json), [examples/batch-vendors-response.json](examples/batch-vendors-response.json) | `domain_batch` — exactly 1 domain: cloudflare.com (95/100, grade A+); 1 credit. Generated locally on Dec 29, 2026 with the updated DomainPosture engine from live public DNS and HTTP(S) observations |
| [examples/incomplete-check-503.json](examples/incomplete-check-503.json) | Excerpt of an HTTP 503 incomplete-check response, generated locally with a simulated DNS failure. The billing field and billing sentence are omitted |
| [examples/assess-ssrf-blocked-error.json](examples/assess-ssrf-blocked-error.json) | SSRF guard rejecting an IP literal (`127.0.0.1`) |

Assessment summary excerpt (`{"domain":"cloudflare.com"}`):

```json
{
  "domain": "cloudflare.com",
  "passiveChecksOnly": true,
  "overallScore": 95,
  "grade": "A+",
  "riskTier": "LOW",
  "summary": "cloudflare.com scored 95/100 (Grade A+, LOW third-party risk) with 2 remediation item(s)."
}
```

## Connect your MCP client

DomainPosture is a **remote Streamable HTTP** MCP server. Every `tools/call` needs your paid Orbitech API key as a Bearer token (see [Pricing](#pricing)). Replace `orb_live_YOUR_API_KEY` with your key.

### Cursor

`~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "orbitech-domain-posture": {
      "url": "https://api.orbitechllc.com/mcp/domain-posture",
      "headers": {
        "Authorization": "Bearer orb_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "orbitech-domain-posture": {
      "serverUrl": "https://api.orbitechllc.com/mcp/domain-posture",
      "headers": {
        "Authorization": "Bearer orb_live_YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json` in your workspace, or run **MCP: Open User Configuration** from the Command Palette:

```json
{
  "servers": {
    "orbitech-domain-posture": {
      "type": "http",
      "url": "https://api.orbitechllc.com/mcp/domain-posture",
      "headers": {
        "Authorization": "Bearer orb_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Claude Desktop

Claude Desktop's `claude_desktop_config.json` launches local stdio servers, so bridge to the remote endpoint with [mcp-remote](https://www.npmjs.com/package/mcp-remote) (requires Node.js). Open **Settings → Developer → Edit Config** and add:

```json
{
  "mcpServers": {
    "orbitech-domain-posture": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.orbitechllc.com/mcp/domain-posture",
        "--transport",
        "http-only",
        "--header",
        "Authorization:${ORBITECH_AUTH}"
      ],
      "env": {
        "ORBITECH_AUTH": "Bearer orb_live_YOUR_API_KEY"
      }
    }
  }
}
```

Then fully quit and relaunch Claude Desktop. On native Windows, if `npx` is not found, use `"command": "cmd"` with `"args": ["/c", "npx", …]`.

### Claude Code

```bash
claude mcp add --transport http orbitech-domain-posture https://api.orbitechllc.com/mcp/domain-posture \
  --header "Authorization: Bearer orb_live_YOUR_API_KEY"
```

### Raw JSON-RPC over Streamable HTTP

```bash
# list tools
curl -s https://api.orbitechllc.com/mcp/domain-posture \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# call domain_assess
curl -s https://api.orbitechllc.com/mcp/domain-posture \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"domain_assess","arguments":{"domain":"cloudflare.com"}}}'
```

## REST API quickstart (curl)

```bash
# Full 5-pillar assessment of a vendor domain
curl -s -X POST "https://api.orbitechllc.com/v1/domain-posture/assess" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain":"cloudflare.com"}'

# Email authentication posture (SPF, DKIM, DMARC, MTA-STS, BIMI)
curl -s -X POST "https://api.orbitechllc.com/v1/domain-posture/email-auth" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain":"example.com"}'

# TLS transport and HTTP security headers
curl -s -X POST "https://api.orbitechllc.com/v1/domain-posture/headers" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain":"cloudflare.com"}'

# Batch endpoint: exactly 1 domain per request
curl -s -X POST "https://api.orbitechllc.com/v1/domain-posture/batch" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d @examples/batch-request.json

# Check several domains: one request per domain
for domain in stripe.com github.com example.com; do
  curl -s -X POST "https://api.orbitechllc.com/v1/domain-posture/batch" \
    -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"domains\": [\"$domain\"]}"
done

# Check remaining prepaid credits
curl -s "https://api.orbitechllc.com/v1/billing/balance" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY"
```

Requests without a valid paid key receive **HTTP 402 Payment Required**. Full schema: [openapi.json](openapi.json).

### TypeScript (Node.js 18+)

```ts
const API_KEY = process.env.ORBITECH_API_KEY!; // orb_live_...
const BASE = "https://api.orbitechllc.com/v1/domain-posture";
const headers = { Authorization: `Bearer ${API_KEY}`, "Content-Type": "application/json" };

async function post(path: string, body: unknown) {
  const res = await fetch(`${BASE}/${path}`, { method: "POST", headers, body: JSON.stringify(body) });
  if (res.status === 402) throw new Error("Paid Orbitech API key required");
  if (!res.ok) throw new Error(`DomainPosture HTTP ${res.status}: ${await res.text()}`);
  return res.json();
}

// 1. Full vendor domain assessment
const report = await post("assess", { domain: "cloudflare.com" });
console.log(report.overallScore, report.grade, report.riskTier);
for (const r of report.remediations) console.log(r.severity, r.issue);

// 2. Email authentication only
const email = await post("email-auth", { domain: "example.com" });
console.log(email.score, email.details.dmarc.policy, email.details.spf.allQualifier);

// 3. Portfolio triage: one request per domain
for (const domain of ["cloudflare.com", "stripe.com", "github.com"]) {
  const batch = await post("batch", { domains: [domain] });
  console.log(batch.results, batch.riskBreakdown);
}
```

### Python (3.9+)

```python
import os, requests

BASE = "https://api.orbitechllc.com/v1/domain-posture"
HEADERS = {"Authorization": f"Bearer ${os.environ['ORBITECH_API_KEY']}"}

# Check a vendor portfolio: exactly 1 domain per request (1 credit per domain)
vendors = ["cloudflare.com", "stripe.com", "github.com", "example.com"]
for domain in vendors:
    r = requests.post(f"{BASE}/batch", headers=HEADERS, json={"domains": [domain]}, timeout=60)
    if r.status_code == 503 and r.json().get("status") == "incomplete":
        print(domain, "incomplete: no score or grade")
        continue
    r.raise_for_status()
    data = r.json()
    for item in data["results"]:
        rep = item.get("report") or {}
        print(item["domain"], item["status"], rep.get("overallScore"), rep.get("grade"), rep.get("riskTier"))

# Header and TLS posture for one vendor
h = requests.post(f"{BASE}/headers", headers=HEADERS, json={"domain": "cloudflare.com"}, timeout=30)
h.raise_for_status()
print(h.json()["tls"]["httpToHttpsRedirect"], h.json()["tls"]["hsts"])
```

## Pricing

Paid-only B2B infrastructure — no free tier, no subscription required. Pay once via Stripe Checkout and your live `orb_live_` API key is issued immediately. Keys are universal across all 8 Orbitech APIs (InvoiceVerify, RailParse, ClearScreen, X12Forge, EntityProof, EdgarPulse, SbomShield, DomainPosture). Credits never expire.

| Pack | Price | Domain checks | Effective price | Buy |
|---|---|---|---|---|
| **Starter** | $29 one-time | 1,000 | $0.029 / check | [Buy Starter →](https://buy.stripe.com/9B63cvbZZ7uV6pI8fW6Vq0l) |
| **Pro** (most popular) | $99 one-time | 5,000 | $0.0198 / check | [Buy Pro →](https://buy.stripe.com/dRmbJ12ppg1r15o0Nu6Vq0m) |
| **Scale** (best value) | $299 one-time | 20,000 | $0.01495 / check | [Buy Scale →](https://buy.stripe.com/fZucN5e87cPf9BU67O6Vq0n) |
| **Enterprise metered** | $0.03 / check | Monthly Stripe Billing Meter | — | Contact Orbitech LLC via [orbitechllc.com](https://orbitechllc.com) |

Each call to `domain_assess`, `domain_email_auth` or `domain_headers` uses 1 credit. `domain_batch` uses 1 credit per domain and accepts exactly 1 domain per request. An incomplete check returns HTTP 503 with no score or grade. Prepaid credits aren't used for an incomplete check. Details and docs: **https://api.orbitechllc.com/domain-posture**

## Use cases

- **Third-party risk management (TPRM) and vendor security reviews** — add objective, repeatable external posture evidence to vendor onboarding and periodic reassessments.
- **Procurement and security questionnaires** — verify vendor claims about email security, HTTPS and DNSSEC.
- **Email deliverability and anti-spoofing programs** — find missing or misconfigured SPF, DKIM, DMARC and MTA-STS.
- **MSSPs and security consultancies** — triage portfolios of client or vendor domains, sending one request per domain.
- **AI agents and security copilots** — assess domains as MCP tools from Claude, Cursor, Windsurf, VS Code or any MCP client.

## Repository contents

| File | Purpose |
|---|---|
| [server.json](server.json) | MCP Registry metadata (`com.orbitechllc/domain-posture`), mirrored from the live well-known endpoint |
| [glama.json](glama.json) | Glama maintainer metadata |
| [openapi.json](openapi.json) | OpenAPI 3.1 specification, mirrored from production |
| [examples/](examples/) | Sample requests and engine outputs |
| [LICENSE](LICENSE) | MIT license for this repository's documentation, metadata and examples |

This repository contains documentation, metadata and examples. The DomainPosture engine itself is a hosted service operated by Orbitech LLC.

## Disclaimer

DomainPosture performs passive, read-only checks of publicly observable DNS records and HTTP(S) responses at the time of the request. Scores and grades are indicative signals for risk triage, not a penetration test, certification or guarantee of a vendor's security. Only assess domains you are authorized to evaluate as part of your vendor, security or business processes. Orbitech LLC is not affiliated with the domains used as examples.

## Support & contact

**Orbitech LLC**
Website: https://orbitechllc.com · Legal & support: https://legal.orbitechllc.com
1250 Western Blvd, Ste L2 #423, Jacksonville, NC 28546, USA

## License

[MIT](LICENSE) © 2026 Orbitech LLC
