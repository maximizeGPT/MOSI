# Audit Discovery Outreach: Operating Plan

Goal: **25–40 problem-discovery calls with audit Senior Managers and Partners in 60–90 days**,
in order to find a problem worth building a company around.

This is research, not sales. The entire plan is designed around that being *actually true*,
because it stops being true the moment a prospect Googles you and finds a pitch.

---

## Status / blockers

| Item | State | Action needed |
|---|---|---|
| Apollo | Authorized, but on the **Free plan**. The entire API returns `API_INACCESSIBLE` | Upgrade to any paid plan for API access, or use the web UI manually. See `apollo-icp.md`. |
| Target list | **29 contacts sourced** without Apollo, all Senior Manager and above | `lists/targets-batch-1.md` (gitignored) |
| Calendly research link | Created, `calendly.com/rayedwasif/discovery-w-mohammed` | Confirm it's hidden from your public page |
| Sending domain | Using `rayedwasif@gmail.com` | None. Plan is built to fit Gmail's limits. See volume math. |
| Existing Calendly page | `calendly.com/rayedwasif` shows *"Let's Discuss your Automation!"* | Deactivate or hide it before outreach starts. See "Credibility leaks". |

Nothing below depends on Apollo. The cold leg now runs on LinkedIn and a hand-built list.

---

## Who you are in this outreach

Verified from your LinkedIn:

- **Deloitte Canada, Toronto**: Staff Accountant (2020, 2021 co-ops) → Staff Accountant 2 → Senior
  Accountant → Senior Accountant 2. Sep 2022 – Jul 2025 full-time.
- **CPA, Ontario**: Aug 2025
- **MNP**: Audit & Assurance co-op, 2019
- **Next 36 / NEXT Canada**: 2022 cohort. Co-founder, Sumer Inc.
- Currently at The Siegfried Group, Silicon Valley, **deliberately not mentioned in any outreach**

Your credibility line is one sentence: *"I spent three years in audit at Deloitte in Toronto and
got my CPA last year."* That is the whole hook. It buys the 20 minutes. Nothing else in the email
is doing meaningful work.

### Conflict guardrails (you chose: personal capacity, no Siegfried mention)

1. Never send from Siegfried infrastructure: no work email, no work laptop, no work Zoom.
2. Never name Siegfried in an email, signature, or on the call. If asked directly, answer
   honestly. Do not lie about your employer, just don't lead with it.
3. **Do not contact anyone Siegfried is actively engaged with or pitching.** You know that list;
   this repo doesn't. Screen it yourself before every send batch.
4. If a call drifts toward anything that looks like Siegfried business development, end it.
5. Check your employment agreement for outside-activity / moonlighting clauses before you scale
   this. Not legal advice, but a Next 36 alum cold-emailing Big 4 partners while at Siegfried is
   exactly the fact pattern those clauses are written for.

---

## Volume math (why Gmail is survivable)

Revised after reviewing your relationships workbook (see `warm-network.md`). Your warm network is
peer-tier and Toronto-weighted, so the cold leg is load-bearing, not supplementary.

| Channel | Contacts | Expected calls | Notes |
|---|---:|---:|---|
| Warm, direct (Partner + SM) | ~9, fewer after conflict screen | 5–8 | Only 9 of your 58 audit contacts are at the tier you want. |
| Warm, referrals from peers | ~20 peers asked | 8–14 | **Highest-leverage activity in this plan.** Every peer intro is worth ~50 cold emails. |
| Cold, sourced list | ~450–500 | 12–20 | 3% reply-to-booked. Carries the entire US market. |
| **Total** | | **25–42** | Meets the 25–40 target. Apollo's free plan caps sourcing, see `apollo-ui-runbook.md`. |

Spread across 90 days, the cold leg is **~6 sends/day**. Gmail handles that indefinitely.

**The constraint that matters:** do not exceed ~25 cold sends/day from a `@gmail.com` address,
and never bulk-paste a list into BCC. If you later want to compress this to 30 days, you need a
custom domain warmed for 2 to 3 weeks first. Gmail will not carry 1,500 sends in three weeks
without landing in spam and risking account limits.

---

## Sequencing: warm first, always

Cold email is strictly worse than a warm intro. You said your ex-Deloitte network is strong, so
the order is not negotiable:

**Weeks 1 to 3: warm only.**
Message every ex-Deloitte peer you'd recognize in a hallway. They are now Managers and Senior
Managers; some are close to Partner. Two asks per person: (a) 20 minutes with them, (b) one
introduction to a Senior Manager or Partner they respect. Zero Apollo needed. Zero deliverability
risk. Fastest path to first insight.

**Weeks 2 to 8: referrals compound.**
Every call ends with the referral ask (see `discovery-call-guide.md`). This is where most of your
Partner-level access comes from. Partners answer their own people, not strangers.

**Weeks 3 to 12: cold fills the gaps.**
Use Apollo only for segments your network doesn't reach: mid-tier and regional firms, and the US
market generally (your network is Toronto-weighted). See `apollo-icp.md`.

**Bay Area advantage, use it.** You're in Silicon Valley. In-person coffee converts far better
than a Zoom link, and the Bay has a dense mid-tier audit presence (Armanino, BPM, Frank Rimerman,
Sensiba, plus Big 4 SF/San Jose offices). For any local contact, the ask should be coffee near
their office, not a Calendly link.

---

## Credibility leaks: fix before the first send

Your emails will say "this is not a sales call." Anyone senior will verify that in about
40 seconds. Right now they'd find:

1. **`calendly.com/rayedwasif`** → *"Let's Discuss your Automation!"* with required questions
   *"What are your top 3 tasks you want to automate with AI?"* and *"Which applications or files
   do you want integrated with ChatGPT?"* That is an AI-automation sales funnel. If a Senior
   Manager lands on your Calendly root, your email is retroactively a lie.
   **Fix:** deactivate or hide that event type for the duration of this research, and only ever
   share the direct research-call link, never the root URL.
2. **LinkedIn**: your recent posts are agentic-AI content. That's fine and even helpful
   (it reads as "technical CPA"), but your headline currently sells Siegfried. Consider whether
   you're comfortable with a prospect seeing that after you deliberately omitted it.
3. **A `@gmail.com` sender** from a CPA. Not fatal for a research ask, and arguably it *supports*
   the "independent, personal capacity" framing, but it's the single biggest reason a Partner
   ignores you. Full name in the display name, `Mohammed Wasif, CPA` in the signature, no logos,
   no links beyond one Calendly URL.

---

## Calendly research event type: created

**Link: `calendly.com/rayedwasif/discovery-w-mohammed`** Use this in every email. Never share the
root `calendly.com/rayedwasif`, which still surfaces the automation sales page.

Check these settings on it:

- **Duration:** 20 minutes (not 30, since the smaller ask converts better at this seniority)
- **Location:** Zoom
- **Custom questions:** none. Every required question you add costs you bookings, and asking
  "what do you want to automate?" destroys the research framing.
- **Visibility:** Secret / hidden, so it does not appear on your public Calendly page.
- **Description:**

> A short, informal conversation about how audit actually gets done day-to-day at your firm.
>
> I spent three years in audit at Deloitte in Toronto (CPA, Ontario) and I'm now doing independent
> research into where the work still breaks down: review cycles, PBC chasing, staffing, whatever
> it is for you.
>
> This is not a sales call. I'm not selling anything, there is no product, and there will be no
> follow-up pitch. I'm asking about your experience, not presenting mine.
>
> Happy to keep anything you share off the record.

Set availability to early mornings and 5 to 7pm local. Senior Managers cannot take a midday call,
and during busy season (Jan–Mar for calendar-year clients) they cannot take any call at all.

---

## Timing reality: this matters more than the copy

Audit has a hard seasonal calendar. Outreach sent into busy season gets ignored by people who
would otherwise have said yes.

- **Jan–March:** dead. Calendar-year-end audits. Do not run cold outreach.
- **April–June:** good. Post-busy-season, reflective, and genuinely willing to complain.
- **July–August:** best. Quietest stretch; also when people take stock and change jobs.
- **Sept–Nov:** good. Planning season.
- **December:** poor. Year-end planning plus holidays.

Today is **August 2026**, the start of the single best window. The 60–90 day plan
lands you finishing in late October, which is well-timed. Front-load the cold leg into
August–September rather than saving it.

---

## Files

| File | What it is |
|---|---|
| `warm-network.md` | What your existing network actually contains, and the hard rule on the Siegfried workbook. **Read first.** |
| `apollo-icp.md` | Target firm lists and exact search filters, by tier and geography. Valid in the Apollo UI today, or via the API after an upgrade. |
| `apollo-ui-runbook.md` | How to work Apollo's web UI within a 75-credit ceiling, including a ready-to-paste browser prompt. |
| `email-sequences.md` | Warm, referral, LinkedIn and cold copy. Send-ready. |
| `research-basis.md` | The evidence behind every copy decision, with sources. |
| `discovery-call-guide.md` | The call itself: question bank, forbidden questions, and how to record findings. |
| `lists/targets-batch-1.md` | 29 sourced contacts, all Senior Manager and above. Gitignored, contact data. |

## Do these three things first

1. **Message 20 ex-Deloitte peers this week** with the Track A email, asking each for an
   introduction upward. Free, immediate, needs no tooling, and worth more than the entire cold leg.
2. **Hide the "Let's Discuss your Automation!" Calendly event** so your research link is the only
   thing a prospect can find.
3. **Start on `lists/targets-batch-1.md` via LinkedIn**, not email. Your Deloitte and CPA
   credentials do the work for you there, and it costs no Apollo credits and risks no mailbox.

---

## How you'll know this is working

Not by call count. By **whether you hear the same specific complaint from three people who don't
know each other.** One vivid problem described three times independently is worth more than
40 polite conversations. Track that, and stop when you have it.
