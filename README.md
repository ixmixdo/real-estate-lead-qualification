# Real estate AI lead qualification: what to ask, what CloseBot charges per message, and the fair-housing checks to run before launch

A working qualifier does three jobs: it answers a new inquiry within seconds, it asks the questions that separate a funded buyer from a browser, and it puts only the scored leads onto an agent's calendar. CloseBot sells that by the message rather than by the seat. The free plan includes 100 AI message responses a month and charges $0.08 per message beyond that; agency accounts pay $0.006 per message. You supply your own OpenAI or Anthropic API key, so the token bill sits outside the subscription.

That last detail is where most budget estimates go wrong, and it is the first thing to model before you compare CloseBot with a flat-fee tool. Below: the full plan structure, the six qualification inputs worth copying, the capture-to-booking chain, and the fair-housing controls that decide whether you can run this at all.

> **Quick pick.** Start on the **free plan**: 100 AI message responses a month, no fee and no commitment to build an agent, $0.08 per message above the cap. Move to a **Business plan** when your monthly volume outgrows the free ceiling and you want a set ceiling with bulk pricing. Agencies reselling qualification to clients go straight to **Agency** at $0.006 per message and set their own markup. 👉 [Build your first CloseBot agent on the free plan](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans, and what none of them include

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | Build your own agent; 100 AI message responses/month included; $0.08 per message over the cap | $0 | Monthly, no commitment | [Open the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | 500 message responses included at the entry ceiling; raise the ceiling monthly for bulk pricing; overage at 2× the per-message rate, drawn from a wallet | Paid monthly; the price scales with the ceiling you choose | Monthly | [Compare Business ceilings](https://app.closebot.com/a?fpr=li87) |
| **Agency** | $0.006 per message; white-label and re-bill clients at your own markup; separate wallets for you and each client | $0.006 per message plus wallet top-ups | Usage-based | [Set up an Agency account](https://app.closebot.com/a?fpr=li87) |

Three costs sit outside every row of that table, and they matter more than the headline rate:

- **AI provider tokens.** CloseBot V2 requires your own API key and does not cover what Anthropic or OpenAI charge you. Your real monthly cost is the CloseBot line plus a token line you control.
- **Knowledge library storage.** Billed on the actual text size of what you upload. For scale, 1MB of text is roughly 1,000 pages, so a brokerage's listing docs and FAQ sheets are not a rounding error, but they are not the main cost either.
- **Overages.** On Business plans, going past your ceiling bills at twice your per-message rate from the wallet. Size the ceiling above your real volume rather than treating it as a target.

Property data is the exception: CloseBot's real-estate tooling, which pulls live property details and checks drive times, is included at no extra cost on any plan.

## The six inputs that actually predict a deal

Financing status, budget, timeline, property specifics, motivation and engagement behaviour do most of the predictive work. A generic SaaS lead score does not transfer, because a real estate inquiry only becomes judgeable once you know whether the person can transact and when.

The question set below is the one to load into your first flow. Ask it the same way of everyone, which is a compliance point as much as a data point.

1. **Financing.** "Are you paying cash, pre-approved, pre-qualified, or still exploring lenders?" Financing readiness is the strongest single predictor of transaction timeline.
2. **Budget.** Take the stated range, then compare it with the price band of the listings the person has opened. The gap between the two is often the most useful number in the record.
3. **Timeline.** Actively searching, one to three months, three to six months, or just browsing.
4. **Property specifics.** Location, property type, bedroom and bathroom counts, must-have features.
5. **Motivation.** Relocation, investment, a life event such as marriage or a growing family, downsizing, or general curiosity. Motivation tends to carry the urgency signal.
6. **Engagement behaviour.** Which listings were viewed, how many times, whether a showing was requested or detailed questions asked.

Sellers and landlords need a separate flow rather than extra questions bolted onto the buyer one: valuation timeline, motivation, property details, and for rentals the lease type.

The three-tier scoring scheme most vendors publish maps cleanly onto those six inputs:

| Tier | What puts a lead there | What happens next |
| --- | --- | --- |
| **Hot** | Cash buyer or mortgage in principle; timeline under 30 days; a specific property in mind | Call within 15 minutes |
| **Warm** | Pre-approved or currently selling; one to three months out; general area interest | Enter a nurture sequence, book a callback |
| **Cold** | No finance arranged; six months or more; research phase | Long-term drip, re-qualify quarterly |

Two rules keep that table honest. Scores should update as new information arrives across channels, not freeze at the first form fill. And a person must be able to override the score, with the model learning from the correction. CloseBot's build model, which splits reusable Personas from Job Flows, puts the question set and branching in your hands, so thresholds are yours to set rather than vendor defaults.

## From inquiry to booked showing

**Capture.** Inquiries arrive from listing portals, brokerage website forms, office email, phone notes, open-house sheets and referrals. Each format carries a different amount of detail, and most arrive without a property reference. The first job is merging them into one record per person, tagged with source and listing.

**Ask.** A conversational flow collects the six inputs with far less drop-off than a multi-field intake form, because the questions adapt to what the person already said.

**Score and route.** Routing should consider agent specialism, area and current pipeline load, not just round-robin. Unqualified leads go into nurture rather than the bin.

**Write back and book.** CloseBot connects natively to HighLevel, HubSpot and LeadConnector, exposes an API for custom CRMs, and fires a webhook when a lead qualifies so you can push it anywhere else. Its real-estate agents book showings straight onto the calendar.

**Reactivate.** Old inquiries, open-house lists and renter waitlists are the cheapest pipeline you own. Import them and let the same flow re-qualify at scale instead of paying for new clicks.

CloseBot's own real-estate page cites 30,000+ daily real-estate messages and 250,000+ appointments booked. Treat those as the vendor's figures, not audited numbers.

## The fair-housing work that has to happen before launch

An automated system's decisions are the brokerage's decisions. The law does not name the technology; it names the outcome. Four inputs are defensible for qualification: budget, timing, property fit and financing status.

- **No proxy variables.** Names, photos, profile data, current neighbourhood and the neighbourhoods someone asks about can all stand in for protected characteristics. Use location only to match properties the person actually requested.
- **No steering.** Answer what was asked and offer listings that match stated criteria. Do not suggest or withhold areas based on an inference about who the person is.
- **Consistent treatment.** Every inquiry gets the same questions, the same response speed and the same routing logic.
- **Paired testing.** Submit two inquiries that differ only in details that must not matter, then compare replies, scores and routing. Repeat after every change to the flow.
- **Log the reasoning.** Record inputs, output and the reason for each routing decision so a person can review it later.
- **Check local law.** Many jurisdictions add protected classes beyond the federal list, and rules in the UK and the Gulf differ. Have counsel read the exact question wording, the routing rules and the prompts.

Asking whether a buyer is pre-approved, paying cash or still deciding is normal qualification, provided everyone gets asked the same way. Rental rules on source of income vary by location, so that wording needs its own review.

## What it costs to run, and where the bill surprises people

CloseBot's per-message rates make the marginal cost of a conversation visible. At the free plan's $0.08 overage rate, a qualification that takes six AI replies costs about $0.48. On the agency rate of $0.006 per message, the same six replies cost about $0.04. Neither figure includes your OpenAI or Anthropic spend.

The flat-fee end of this category bundles the AI cost into the subscription instead. One vendor publishes $40/month for 1,000 credits, $150 for 6,000 and $500 for 20,000, with extra credits at $40 per 1,000, one credit per text message and 10 credits per minute of voice. That ten-to-one gap between text and voice is the number to watch in any credit-based model: voice minutes are where these bills escalate.

So the comparison is not "cheap versus expensive". It is predictable versus variable. A flat credit plan caps your exposure and hides your token usage. CloseBot's model gives you a low floor, a transparent per-conversation rate, and a token bill you have to forecast yourself. If your volume is steady and modest, the second structure is usually cheaper. If it spikes unpredictably, model the spike before you commit.

👉 [Start on the free plan and watch your actual message count for a month](https://app.closebot.com/a?fpr=li87) before picking a Business ceiling. That single month of real data beats any estimate.

## Who should not buy this

- **Under roughly 50 inquiries a month.** A shared inbox and a saved reply will qualify those leads fine. The setup time costs more than it saves.
- **Teams with no CRM.** The value of qualification is what happens after the score, which is routing and follow-up. Without a system to route into, you are paying for a chat widget.
- **Anyone whose property data needs to sit outside the United States.** CloseBot's property lookup tools are US-only, though qualification, booking and other tools work internationally and in any language.
- **Buyers who want one all-inclusive invoice.** Bring-your-own API keys is a structural choice, not a temporary one. If you do not want to manage a provider account, a credit-based plan fits better.
- **Phone-led offices.** CloseBot's real-estate tooling is built around messaging and CRM-native flows. If most of your inquiries arrive as calls, confirm how those get captured before you build anything.
- **Anyone migrating an existing bot.** One G2 reviewer's complaint is worth knowing: retiring V1 Classic pushed existing users onto V2 whether or not they were ready. Budget rebuild time if you are moving a live flow.

## FAQ

**How fast does the first reply need to be?** Fast enough that a useful answer beats the other agents the buyer contacted. Harvard Business Review made this point about online sales leads in 2011, and that research covers multiple industries and is now well over a decade old, so use it as direction rather than a benchmark. Measure your own first-reply time by source and by hour of day before assuming the gap is small.

**Can a person override the AI's score?** Insist on it. The score should be a routing convenience, not a verdict, and corrections should feed back into the flow.

**Can one account serve several branches?** The Agency plan is built for that: white-label, per-client wallets and re-billing at your own markup.

**How long does setup take?** CloseBot is self-serve: you build the agent yourself, starting free with no commitment. The calendar time depends on how many flows you build and how clean your CRM data is, not on a vendor onboarding queue.

**What has to be documented for compliance?** The question set, the routing rules, the prompts, and a log of inputs, outputs and reasons for each decision. Have counsel review all of it before launch, then re-test with paired inquiries after every change.

## Picking a plan by size

A one or two person shop handling under 100 AI conversations a month belongs on the free plan, paying $0.08 for the occasional overage. A small team with one CRM and steady portal flow wants a Business plan, with the ceiling set about 30% above the highest month you measured, because overage bills at twice your rate. An agency or a brokerage reselling qualification to its own clients wants Agency at $0.006 per message, where the margin is the markup you set.

Two things to confirm before you enter card details. First, the exact Business ceiling you are buying and its per-message overage rate, since that 2× multiplier is what turns a good month into a surprising invoice. Second, your own token budget with OpenAI or Anthropic, which no CloseBot plan covers.

👉 [Open a CloseBot account and build the first qualification flow for free](https://app.closebot.com/a?fpr=li87)
