# CASE-01: "Signal Degraded" on every page

| Field | Value |
|---|---|
| Date | 26 November 2026 |
| Reported symptom | The status indicator on every page reads **"Signal Degraded"** (amber). Visitors take it to mean the data is broken |
| Impact | Every visitor sees the warning. Trust cost: a status that is always amber teaches people to ignore it, so a real outage would go unnoticed |
| Priority | Medium: no data loss confirmed, but visible to all users and damaging to trust |
| Outcome | Resolved. Two false-alarm causes fixed and deployed the same day; one real condition remains and is now correctly the only thing shown |

## 1. Triage: what exactly is the user seeing?

The indicator in the web app does not decide anything itself. It repeats the status published by
the back end's public health endpoint. So the first question was not "is the web app broken?" but
"why does the back end say degraded?". That ruled out a front-end fix: **hiding the label would have
removed the symptom and kept the problem.**

## 2. Investigation: measure before guessing

I read the public health endpoint 40 times, once every 15 seconds, and recorded each component:

| Component | Degraded in |
|---|---|
| Overall status | 40 / 40 readings |
| RPC providers (blockchain data access) | 40 / 40 |
| Market prices (price coverage) | 40 / 40 |
| Live data stream | 2 / 40 (two consecutive readings) |
| Stale or errored views | 0 / 40 |

At the same time: engine alive, zero errors, every data loop inside its freshness limit. **The
data was current. The status was not reflecting user impact.**

Then I compared with earlier release records: the RPC warning had been present on and off since
15 November, so this was long-running, not a new break.

## 3. Root cause: three separate things

| # | What triggered "degraded" | Real problem? |
|---|---|---|
| A | A **backup data provider on a free plan** was being paced by our own rate limiter (background work paused to stay inside its monthly allowance). The health check counted that normal behaviour as a warning. A second trigger: an unused last-resort provider answering slowly | **No.** Nothing could be billed, and the main providers were serving every request |
| B | **Price coverage** fell just under an 80% threshold. Coverage sat right on the line and flipped back and forth | **Partly.** Some tokens have no price route; the hard threshold with no tolerance made it flap |
| C | The **live stream** reported "disconnected" during the few seconds of a normal reconnect | **No.** Data never went stale; the check caught the gap between disconnect and reconnect |

The design rule behind all three: *any* single warning turned the whole public status amber.

## 4. Resolution

Proposed, approved, built, tested and deployed in one day, changing reporting logic only, not
how data is fetched:

1. **Provider check:** normal pacing on a provider that cannot be billed is no longer a warning;
   a slow provider counts only if it is actually serving traffic. Real failures (provider down,
   paid quota near its limit, all providers failing) still warn or fail.
2. **Stream check:** "disconnected" only after more than 30 seconds down, not during a reconnect.
3. **Price coverage:** measure first what the unpriced tokens are, then set a tolerance from data
   rather than from a guess.

Each change came with tests for both sides: the false alarm must clear **and** the real failure
must still be reported (22 new tests; full test suite compared before and after). The package had
a rollback script restoring the previous files byte for byte.

## 5. Verification and follow-up

After deployment, causes A (pacing) and C (reconnect) no longer raised the status. The indicator
stayed amber for two **genuine** reasons, which is the intended behaviour:

- the backup provider had then used 73% of its monthly allowance (above the 70% warning line), and
- a real drop in price coverage from one price source.

Lesson recorded: a status indicator is only useful if amber means "something a user would care
about". Fix the signal, never hide it.

## 6. Customer communication

Written for this case study as the status-page note I would publish.

**English**

> **Status: Degraded — your data is current.**
> Our status indicator has shown "Degraded" today. We have checked: token data, risk flags and
> prices are up to date, and no information was lost. The warning came from internal checks that
> were stricter than needed, and we have corrected them. One remaining warning is real: prices for
> a small share of new tokens are temporarily unavailable from one source. We will update this note
> when it is resolved.

**Français**

> **État : dégradé — vos données sont à jour.**
> Notre indicateur d'état affiche « Dégradé » aujourd'hui. Nous avons vérifié : les données des
> tokens, les alertes de risque et les prix sont à jour, et aucune information n'a été perdue.
> L'alerte provenait de contrôles internes plus stricts que nécessaire, que nous avons corrigés.
> Une alerte reste justifiée : le prix d'une petite partie des nouveaux tokens est temporairement
> indisponible auprès d'une source. Nous mettrons cette note à jour dès que ce sera résolu.
