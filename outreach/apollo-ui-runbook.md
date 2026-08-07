# Apollo Web UI Runbook (for Claude in Chrome)

The Apollo **API** is blocked on the Free plan, but the **web UI** is not — and your 75 lead
credits are spendable there. This is the runbook for driving it, either by hand or by handing it
to Claude in Chrome on your own machine.

> Claude in Chrome runs in your local browser with your Apollo session. A remote Claude Code
> session cannot reach it. Run this from your own machine, signed into Apollo.

---

## Credit budget — read this first

You have **75 lead credits** this cycle (resets 2026-09-06) and **0 export credits**.

- Searching and viewing results is free.
- **Revealing an email costs 1 credit.** 75 reveals is your hard ceiling this month.
- With 0 export credits, CSV export is likely unavailable — plan to copy results manually or work
  inside Apollo.

So: **do not bulk-reveal.** Filter hard, eyeball the list, and reveal only people you would
genuinely email. 75 well-chosen reveals beats 75 wasted ones, and you can't undo a spend.

---

## The prompt to give Claude in Chrome

Paste this verbatim once you have Apollo open:

> I'm on Apollo.io. Build a People search with these filters, then stop and show me the result
> count before revealing anything — email reveals cost credits and I only have 75.
>
> **Job titles** (add each as a separate title filter):
> Audit Partner, Assurance Partner, Partner Audit, Partner Assurance, Audit Senior Manager,
> Senior Manager Audit, Senior Manager Assurance, Assurance Senior Manager, Senior Audit Manager,
> Audit Director, Assurance Director
>
> **Seniority:** Partner, Director, Manager, Senior
>
> **Person location:** United States
>
> **Company:** filter by these domains —
> grantthornton.com, bdo.com, rsmus.com, bakertilly.com, crowe.com, cbiz.com, cohnreznick.com,
> eisneramper.com, plantemoran.com, wipfli.com, armanino.com, withum.com, cbh.com, weaver.com,
> aprio.com, bpm.com, elliottdavis.com, sensiba.com, frankrimerman.com
>
> **Email status:** Verified only.
>
> Then report how many results there are and show me the first page. Do not reveal any emails
> until I tell you which ones.

Then a second pass for Canada: same titles and seniorities, **Person location: Canada**, domains
`mnp.ca, richter.ca, doanegrantthornton.ca, bakertilly.ca, bdo.ca, rsmcanada.com, crowemackay.ca,
crowesoberman.com, segalgcse.com, zeifmans.ca, welchllp.com, fullerllp.com`.

---

## Which 75 to spend

Reveal in this order until credits run out:

1. **Bay Area Senior Managers and Partners** — you can offer coffee instead of a Zoom link, which
   converts far better. Armanino, Frank Rimerman, Sensiba, BPM.
2. **Anyone whose profile shows ex-Big 4 audit experience** — especially ex-Deloitte. Your opening
   line writes itself and they'll recognise the world you're describing.
3. **Audit methodology / quality / professional practice roles** — these people think about "where
   audit breaks down" as their actual job.
4. **Everyone else**, mid-tier before Big 4.

**Skip entirely:** anyone `D`-flagged in the Siegfried workbook (see `warm-network.md`), anyone at
Deloitte you personally reported to, and Big 4 generally on this first pass — their gateways filter
cold mail hard and you'd be spending scarce credits on the lowest-yield segment.

---

## Do NOT use Apollo sequences

Even if the UI offers it. Sequence-sending from a `@gmail.com` address is a fast route to Gmail
throttling your account. Apollo is a **data source** here, nothing more — take the verified
addresses out and send by hand, ~6–25/day, per `email-sequences.md`.

---

## If the UI also turns out to be gated

Free-plan limits change. If reveals are blocked or export is unavailable, the fallback already
works and needs no Apollo at all: `lists/targets-batch-1.md` has 29 sourced contacts, all Senior
Manager and above, found by LinkedIn/web search. Extend it the same way, and reach people via
LinkedIn connection requests rather than email — with your Deloitte and CPA credentials on the
profile, that channel converts better than cold email anyway.
