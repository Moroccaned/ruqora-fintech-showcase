# CASE-02: Test site loads no market data

| Field | Value |
|---|---|
| Date | 22 September 2026 |
| Reported symptom | On a new, access-restricted test (staging) site, the dashboard panels stayed empty. The same pages worked in production |
| Impact | Internal only: a release candidate could not be tested with real data |
| Priority | Medium: blocks the QA of a release, no customer impact |
| Outcome | Resolved in staging. Production configuration not changed |

## 1. Triage

"Works in production, fails in staging" with the same code points to a difference in
**environment**, not in the code. Candidate differences:

1. The access gate protecting the staging site
2. The staging site's Content Security Policy
3. The public API refusing requests from the new staging address (cross-origin rules, CORS)

## 2. Investigation

I tested each candidate directly instead of guessing:

| Test | Result |
|---|---|
| Same API request with the production address as origin | Data returned, with the header that allows the browser to use it |
| Same request with the staging address as origin | Data returned **without** that header, so the browser discards it |
| Browser "preflight" check for the wallet-tracking feature from staging | **HTTP 400 "Disallowed CORS origin"** |
| Staging access gate and security policy | Behaving as configured; not the cause |

Root cause: **the public API only trusts the production web addresses.** The new staging address
was not on its list, so browsers on staging were not allowed to read the responses.

## 3. Options considered

| Option | Why / why not |
|---|---|
| Add the staging address to the production API's allowed list | Changes production for a test need; postponed until it could go through a normal release |
| **Staging-only relay on the staging site itself** | Fixes staging without touching production. Chosen |

## 4. Resolution

A small relay running on the staging site, which forwards only approved public read requests to
the API from the same address as the page, so no cross-origin rule applies. Its limits:

- read-only (GET) requests only, to a fixed list of public endpoints and fixed upstream addresses;
- only for a verified, signed-in staging viewer;
- forwards no cookies, credentials or origin headers;
- refuses redirects, private paths and unexpected query strings; responses are never cached.

## 5. Verification

- A real browser run against the candidate, with live public data: every data view rendered,
  every relay refusal case behaved as expected, no page errors.
- Security checks before deployment: the access gate (24 probes) and the relay's refusal paths.
- Side-by-side record of production and staging configuration, to prove production was unchanged.

Note recorded during QA: some cards still showed "unavailable" for a few fields. That was checked
separately: those fields were missing upstream at that moment, which is a different issue from the
relay and was not mixed into this case.

## 6. Communication

Internal update to the release ticket, as written for this case study:

**English**

> Root cause found: the public API does not accept requests from the staging address (CORS), so the
> browser drops the data. Production is not affected. Fix: a read-only relay on the staging site,
> limited to public endpoints. Verified with a real browser and live data. Production configuration
> unchanged. QA of the release can continue.

**Français**

> Cause identifiée : l'API publique n'accepte pas les requêtes provenant de l'adresse de test
> (CORS), donc le navigateur ignore les données. La production n'est pas concernée. Correctif : un
> relais en lecture seule sur le site de test, limité aux points d'accès publics. Vérifié avec un
> vrai navigateur et des données réelles. Configuration de production inchangée. La recette de la
> version peut reprendre.
