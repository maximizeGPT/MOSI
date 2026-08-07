# Apollo ICP & Search Spec

> ## ⚠️ Apollo is on the Free plan — the API is fully blocked
>
> Authorization is done and the connection works, but **every Apollo API endpoint returns
> `API_INACCESSIBLE` on a Free plan**, confirmed against both:
>
> - `api/v1/mixed_people/api_search` (prospecting) — blocked
> - `api/v1/people/match` (enrichment) — blocked
>
> Account state: **75 lead credits**, **0 export credits**, waterfall email/phone disabled.
> Those 75 lead credits are only spendable inside the Apollo **web UI** — they cannot be reached
> through MCP or the API.
>
> **What this means:** Apollo can't source or enrich anything programmatically until the account
> is on a paid plan. Two ways forward:
>
> 1. **Upgrade Apollo.** Paid plans include full API access, at which point every spec below runs
>    as written.
> 2. **Use the Apollo web UI manually** with the filters below, or skip Apollo entirely. Batch 1
>    of the target list (`lists/targets-batch-1.md`, gitignored) was sourced by web/LinkedIn search
>    instead and needs no Apollo at all.
>
> The specs below are correct and unchanged — they're written against Apollo's real filter fields
> and work either in the UI today or via the API after an upgrade.

Nothing here needs interpretation — it's meant to be executed.

**Weighting: ~70% US / 30% Canada.** Your warm network is Toronto-heavy, so cold outreach exists
primarily to buy you the US market.

---

## Saved Search 1 — Mid-tier, US (primary)

This is the highest-yield segment. Real budget, real pain, reachable inboxes, and decisions that
don't require a global technology committee.

**Titles** (`person_titles`)
```
Audit Partner
Assurance Partner
Partner, Audit
Partner, Assurance
Audit & Assurance Partner
Audit Senior Manager
Senior Manager, Audit
Senior Manager, Assurance
Assurance Senior Manager
Senior Audit Manager
Audit Director
Assurance Director
Director, Audit
```

**Seniority** (`person_seniorities`): `partner`, `director`, `manager`, `senior`

**Person location** (`person_locations`): United States — prioritize metros in this order:
San Francisco Bay Area, Los Angeles, Seattle, Chicago, New York, Dallas, Atlanta, Boston, Denver

**Companies** (`q_organization_domains_list` — use domains, not names; Apollo's name matching is
noisy for firms with many legal entities):
```
grantthornton.com   bdo.com          rsmus.com        bakertilly.com
crowe.com           forvismazars.us  cbiz.com         cohnreznick.com
eisneramper.com     mossadams.com    plantemoran.com  wipfli.com
armanino.com        withum.com       cbh.com          weaver.com
aprio.com           bpm.com          elliottdavis.com ksmcpa.com
rehmann.com         doeren.com       hcvt.com         sensiba.com
frankrimerman.com   schellman.com    novoco.com       hoodstrong.com
```
> Verify `mossadams.com` and `bakertilly.com` still resolve as separate orgs — those two announced
> a merger and the domain/entity structure may have consolidated. Same for `forvismazars.us`.

**Employee count** (`organization_num_employees_ranges`): `201,500` · `501,1000` · `1001,5000`

**Email status** (`contact_email_status`): `verified` **only**. Do not send to guessed emails from
a Gmail address — bounces are what get personal Gmail accounts throttled.

**Target size:** ~250 contacts.

---

## Saved Search 2 — Mid-tier & regional, Canada

Same titles and seniorities. `person_locations`: Canada — Toronto, Vancouver, Calgary, Montreal,
Ottawa.

**Domains:**
```
mnp.ca          richter.ca        doanegrantthornton.ca   bakertilly.ca
bdo.ca          rsmcanada.com     crowemackay.ca          crowesoberman.com
segalgcse.com   zeifmans.ca       welchllp.com            davismartindale.com
fullerllp.com   krpgroup.com      smythecpa.com           hendrymarshall.ca
```

**Exclusion — important:** exclude every name that appears in the `D`-flagged rows of the
Siegfried workbook (see `warm-network.md`). Build that exclusion list manually before importing;
do not paste workbook data into Apollo.

**Target size:** ~120 contacts.

---

## Saved Search 3 — Big 4 (low expectations, run last)

`deloitte.com` · `pwc.com` · `ey.com` · `kpmg.com` (+ `.ca` variants), US and Canada.

Set expectations honestly: Big 4 mail gateways filter external cold mail aggressively, Apollo's
data on these domains skews stale, and partners there have internal tooling teams that make them
the least likely to engage with an outsider's research. Expect a 1–2% reply rate against 4–6% for
mid-tier.

**Run it anyway, but small — ~80 contacts — and only after Searches 1 and 2 are in flight.**
Your Deloitte alumni angle plays best here, so it's worth testing; just don't fund the plan on it.

**Hard exclusion:** anyone `D`-flagged in the workbook, and anyone you personally reported to.

---

## Search 4 — Regional / small firms (optional overflow)

`organization_num_employees_ranges`: `51,200`, industry `accounting`, US + Canada, same titles.
Highest reply rate and most candid conversations of any segment; smallest budgets. Use as filler
if Searches 1–3 underdeliver.

---

## Enrichment and hygiene

1. **Verified emails only.** Filter hard.
2. **Deduplicate against the workbook exclusion list** before export.
3. **Cap the export at ~500 total.** More than that is wasted — you cannot send it from Gmail
   inside 90 days, and a list you can't work is just a credit burn.
4. **Do not use Apollo sequences to send.** Your mailbox is Gmail; Apollo sequence sending from a
   `@gmail.com` address at any real volume is how the account gets limited. Use Apollo for data,
   send manually. Export to CSV, work it in batches of ~25/day.
5. **Personalize the first line of every cold email.** Non-negotiable at this volume — 6 sends a
   day means you have the time, and it's the entire difference between a 1% and a 5% reply rate.

---

## Title caveat worth thinking about

You're targeting Senior Managers and Partners, which is right if the problems you care about are
*practice-level*: realization, staffing, review bottlenecks, engagement economics, quality
management.

If the problems you care about are *doing-the-work* problems — testing, tie-outs, PBC chasing,
workpaper review cycles — then Managers and Senior Associates know them far better and answer
email far more readily. Partners will describe the problem they wish they had; seniors will
describe the one they have.

Since you chose fully-open discovery, consider running a small parallel batch at
Manager / Senior Associate level. It costs little and will likely produce your sharpest material.
