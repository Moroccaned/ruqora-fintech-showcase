# Ruqora: market-data platform case study

**Ruqora** ([ruqora.trade](https://ruqora.trade)) is a live web platform for researching new Solana
tokens: what is launching, which risk signals a token shows (liquidity leaving, concentrated
holders, creator behaviour), and the evidence behind each flag. Visitors can use it as guests;
free accounts keep watchlists and research history.

This repository is a **documentation-only case study**. Ruqora is a commercial project and its
source code, data pipeline and scoring logic are private. What is here: what the product does, how
it is built at a high level, how it is operated, and two real support investigations written up as
cases.

![Ruqora research desk with live data](screenshots/ruqora-overview.png)

*Public page, captured 11 December 2026 with analytics declined. Live data; nothing on the page is a
recommendation.*

## What the platform does

| Capability | Detail |
|---|---|
| Live launch monitoring | Hundreds of new tokens tracked at once, each classified (flagged, needs review, no major flags, still being read) |
| Risk evidence | Liquidity exits, holder concentration, creator history and other signals, each shown with its evidence and age |
| Token investigation | One page per token: pool, holders, creator, risk timeline |
| Guest mode | Three free investigations without an account, enforced on the server, not in the browser |
| Accounts | Free accounts with watchlists and saved research |
| Status reporting | A public health signal ("Core live / Degraded") that repeats what the back end reports about itself |
| Owner console | Usage, activity and infrastructure views for operating the service |

## Architecture (high level)

```mermaid
flowchart LR
  subgraph Providers["External data providers"]
    RPC["Blockchain RPC providers<br/>(primary, backups, last resort)"]
    PX["Price and market APIs"]
  end
  subgraph Core["Ruqora Core (Python, Linux server)"]
    ENG["Engine: collectors, risk checks,<br/>rate limits, failover"]
    MED["Health monitor<br/>(12 self-checks)"]
    API["Public API (FastAPI)"]
  end
  subgraph Edge["Cloudflare"]
    WEB["Web app (React, TypeScript)<br/>Pages"]
    FN["Edge functions + D1 database<br/>(accounts, guest limits, analytics)"]
  end
  RPC --> ENG
  PX --> ENG
  ENG --> API
  MED --> API
  API --> WEB
  WEB <--> FN
```

- **Several providers per data source**, with per-provider rate limits, retries, circuit breakers
  and automatic failover, so one provider's outage or quota does not take the service down.
- **Self-monitoring.** A health monitor runs a set of checks and publishes a public status. The web
  app shows that status as it is and never hides it.
- **Release discipline.** Every server change is built as a package with an install script, a
  verification script and a byte-for-byte rollback script, then watched for a fixed period after
  install.

## Technologies

Python · FastAPI · JavaScript / TypeScript · React · Cloudflare Pages, Functions and D1 · Linux ·
systemd · Playwright (browser checks) · pytest

## Support investigations

Two real cases, written in the structure I used for incidents in IT service management: report,
triage, investigation, root cause, resolution, communication. Server names, internal addresses,
file paths and code are left out.

| Case | Summary | Outcome |
|---|---|---|
| [CASE-01: "Signal Degraded" on every page](cases/CASE-01-status-degraded.md) | The public status was amber all day. Users read it as an outage. Was it one? | Three causes found; two were false alarms and were fixed; the remaining amber is a real condition and is now reported as such |
| [CASE-02: Test site loads no market data](cases/CASE-02-staging-cors.md) | A new test environment showed empty panels while production worked | Root cause isolated to a cross-origin rule; staging-only fix, production untouched |

Each case ends with the customer-facing message **in English and French**.

## What I did

I designed, built and operate Ruqora on my own: product, front end, back end, deployment and
monitoring. The case studies here are the part most related to support work: reading a report
carefully, separating symptoms from causes, proving each step with evidence, fixing without
side effects, and explaining the result in plain language.

## Disclaimer

Ruqora shows market data and risk signals for research. It is not investment advice. This case
study describes the product; it does not recommend any token or trade.

---

© 2026 Moroccaned. Text and screenshots in this repository: all rights reserved.
