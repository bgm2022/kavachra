# Kavachra: AI Security Operations Network (simulation)

*Kavach* (Sanskrit: armour) + Chandra. An interactive simulation of an AI-driven SOC that scans an organisation's security environments, correlates suspicious activity and IOCs with OSINT and dark web intelligence, and sends scored incidents to L2 and L3 analysts every 15 minutes.

Author: **Basu Chandra** (CTI & AI for cyber defence) · [LinkedIn](https://www.linkedin.com/in/basu-chandra-1437b0199/) · License: MIT

**Live demo:** https://bgm2022.github.io/kavachra/ (after GitHub Pages is enabled, see below)

![Console](docs/console.png)

> **This is a simulation.** Every asset, user, IP address (RFC 5737 documentation ranges), domain, hash and intelligence source is synthetic. It doesn't connect to any real system. It shows how the operating model works, so it can be discussed, demoed and built on.

## What it shows

| Stage | What happens |
| --- | --- |
| **Sources** | 10 internal environments (SIEM, EDR/XDR, identity, email, firewall/proxy, cloud, DLP, vulnerability scanner, OT/ICS, AI application gateway) and 6 intelligence sources (OSINT reputation, sandbox, dark web collectors, Telegram monitoring, paste sites, geopolitical briefings). Each can be disconnected to see coverage drop. |
| **Internal scan** | Background telemetry produces findings at a rate scaled by coverage. |
| **Correlate** | Each indicator is checked against OSINT reputation and dark web mentions, which raise its risk. |
| **Risk score** | Findings are grouped by asset/user or by attack scenario and scored. Low-risk noise is suppressed and counted. |
| **Dispatch** | Every 15 minutes (simulated): High goes to **L2**, Critical to **L3**. Critical can page L3 immediately (toggle). |

### Attack scenarios you can inject
1. **Ransomware precursor:** RDP brute force from an IP sold on an access-broker forum, then a PowerShell beacon to C2.
2. **Dark web credential leak:** corporate credentials in a combo-list channel, then a foreign sign-in after MFA fatigue.
3. **BEC lookalike domain:** invoice-change phishing from a newly registered lookalike domain.
4. **Prompt injection on internal AI:** a poisoned shared document makes the internal LLM assistant leak HR data (MITRE ATLAS AML.T0051 / AML.T0057).
5. **Data exfiltration:** a large upload from a server account to consumer cloud storage.

### AI analyst case file
For each incident the engine writes a summary, shows the reasoning chain (scan → OSINT → dark web → ATT&CK/ATLAS mapping → routing), and lists recommended actions. **Every containment step needs an analyst's approval.**

![Case file](docs/case-file.png)

### Client API and sharing
Documented endpoints for tenants: `GET /v1/incidents`, `GET /v1/incidents/{id}`, `GET /v1/iocs`, `POST /v1/iocs`, `POST /v1/webhooks` (HMAC-signed), and a TAXII 2.1 collection. The page generates per-tenant keys, shows the live webhook payload in Kavachra JSON or **STIX 2.1** format, and keeps a delivery log.

![Client API](docs/client-api.png)

## Run it

It's one static HTML file with no build step and no dependencies.

```bash
git clone https://github.com/bgm2022/kavachra.git
cd kavachra
open index.html        # macOS  (Windows: start index.html, Linux: xdg-open index.html)
```

**GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save. The demo is then live at `https://bgm2022.github.io/kavachra/`.

## Design decisions
- **15-minute batching** instead of alert-by-alert paging: analysts get grouped, scored incidents, and noise is suppressed before it reaches a person. Critical incidents can bypass the cycle.
- **Intel changes the score, not the verdict alone:** an OSINT "malicious" hit or a dark web mention raises risk, but routing still depends on what was seen inside the network.
- **Human in charge of response:** the AI drafts and ranks; containment waits for approval.
- **Security for AI is in scope:** the internal LLM assistant is treated as an attack surface like any other, mapped to MITRE ATLAS.
- **Coverage is visible:** disconnecting a source lowers coverage and the scores it feeds, so blind spots show up.

## Roadmap to a real deployment
- Replace the simulated scan with connectors: SIEM search APIs, EDR alert APIs, identity sign-in logs, email gateway verdicts.
- Plug in real enrichment: open OSINT reputation feeds, a sandbox, and a licensed dark web intelligence source.
- Move scoring and grouping into a backend service with a queue, and keep the browser page as the analyst console.
- Add an LLM-based triage agent with output validation (grounding checks against the raw evidence) before anything is shown as a summary.
- Implement the API with OAuth2 client credentials per tenant and signed webhooks.

## Related project
[socmint-coord](https://github.com/bgm2022/socmint-coord): detects coordinated account networks and misinformation narratives across X, Telegram and YouTube.
