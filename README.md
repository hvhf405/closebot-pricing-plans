# AI appointment setter for coaches: what you'll actually pay, why per-call and per-conversation billing aren't comparable, and which plan fits your DM volume (full CloseBot plan table)

Entry-level AI setters for coaches sit between $250 and $497 a month. Setterr charges $250 for 500 conversations with no per-lead fee. Intellicoach charges $497 for 20 booked calls, then $40 for each call after that. CloseBot starts at $0 with 100 AI messages a month and prices its paid tiers by message volume, which makes it the cheapest place to test an agent and the easiest place to lose track of what a single conversation costs you.

Below: every CloseBot plan, the three billing meters with the arithmetic worked out, the costs that never make it onto a pricing page, and the structural limit that decides whether CloseBot fits your setup at all.

> **Where to start:** CloseBot's Free plan. $0, 100 AI messages a month, no commitment, and you build the agent yourself. Run your own threads through it until you hit the cap, then decide.
> 👉 [Start on CloseBot's free plan](https://closebot.com/plans?fpr=li87)

One caveat before you click: CloseBot replies on the channels your CRM already owns. If you don't run a CRM yet, read that section first, because it changes the answer for you.

## Every CloseBot plan side by side

| Plan | What you get | How you're charged | Best for | Start |
| --- | --- | --- | --- | --- |
| **Free** | Build your own custom agent; 100 AI messages a month included | $0, then $0.08 per message past the 100 | One-person operations testing agent quality on real threads | [Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | Built for companies running agents inside their CRM for lead qualification and booking; message costs sit inside the plan price | Plan price covers your message allowance; going over draws from a prepaid wallet instead of triggering an invoice | Coaches already running HighLevel or HubSpot | [Business plan](https://closebot.com/plans?fpr=li87) |
| **Agency** | White-label client portal, re-billing of all costs, 50+ extra templates, 24/7 human support, client wallets topped up through your own Stripe | Billed per message, re-billed to clients at whatever markup you set; one user included, $5 per extra user; 7-day trial | Agencies and consultants running setters on behalf of clients | [Agency plan](https://closebot.com/plans?fpr=li87) |
| **Growth** | SLAs, compliance, quarterly audits, high volume | Custom quote | Teams with procurement, compliance or audit requirements | [Growth plan](https://closebot.com/plans?fpr=li87) |

CloseBot splits the product into Free, Business and Agency, with Growth sitting above them for companies that need contractual guarantees. Across the paid tiers the plans page lists unlimited team seats, advanced agent actions, up to 100k AI replies, unlimited training uploads and larger template libraries. The white-label portal, the re-billing mechanics and the 24/7 human support are agency-side features.

For Business, Agency and Growth, the number worth pinning down in writing is your message allowance, not the headline price. Messages are the meter that moves the bill, and every tier above Free is quoted per account.

## The line items that decide your real bill

| Cost | What it is |
| --- | --- |
| Free-plan overage | $0.08 per message after the first 100 |
| Paid-tier overage | Wallet-based protection: you top up, you don't get a surprise invoice |
| AI provider tokens | CloseBot V2 runs on your own OpenAI or Anthropic API keys; token spend is yours and sits on top of the plan |
| Knowledge library | Billed on the text volume you upload, with roughly 1MB working out to about 1,000 pages |
| Extra users (agency) | $5 per user beyond the one included in the base plan |
| Re-billing (agency) | The per-message cost you pass through to clients at your own markup |

The token line is the one that surprises people. A $0 plan is free from CloseBot, but you still pay your AI provider for every reply your agent generates. Budget for it the same way you'd budget for ads: small at test volume, real once you're running hundreds of threads a month.

There's a second counting quirk inside the message meter. One message normally equals one segment. If you build on the Agent Node and unlock the unlimited instruction size with multiple tools attached, you're billed token costs instead, which means a single message can consume several segments. Tool-heavy agents cost more per reply than a plain conversational one. 👉 [Compare CloseBot's tiers on the plans page](https://closebot.com/plans?fpr=li87)

## Per call, per conversation, per message: three meters, three different bills

This is where most comparisons fall apart, because the four main options don't sell you the same thing.

**Per booked call.** Intellicoach's Core plan is $497 for 20 booked calls, which works out to $24.85 a call. Growth is $997 for 45 ($22.16 each) and Scale is $1,497 for 80 ($18.71 each). Every call beyond your allowance costs $40. The definition matters: a call counts when the AI was active in the conversation and the call is confirmed on your calendar inside the billing period. Calls you close yourself, from threads you took over, don't count against the plan. Annual billing gets you two months free, so Core drops from $5,964 to $4,970, a saving of about 16.7%.

**Per conversation.** Setterr charges $250 a month for 500 conversations, with no per-lead fee. That's $0.50 per conversation whether or not it ends in a booking.

**Per message.** CloseBot's free tier runs $0.08 per message past the first 100. On agency plans the per-message cost is a fraction of a cent and you re-bill it.

**Per usage, quoted.** ShowMe doesn't publish a price at all. It's agreed per customer based on usage, usually starting with a small case like the list from your last launch.

Now the arithmetic that matters. Pull up one of your own DM threads and count the messages from first reply to booked call. Say it's 25. Five hundred conversations at 25 messages each is 12,500 messages. On CloseBot's free-tier overage rate that's $1,000. The same 500 conversations on Setterr is $250 flat. On a paid CloseBot tier, where message costs sit inside the plan price, it depends entirely on the allowance you negotiate.

So treat the $0.08 as a testing rate. It's what you pay to find out whether the agent handles your leads well, and it's a reasonable price for that. At scale you want messages inside a plan price, or a per-conversation plan, depending on how long your threads run.

The practical rule: if you book fewer than about 10 calls a month, per-call pricing at $24.85 and up is the most expensive way to buy, because you're paying for a booking capacity you're not using. If you book 30 to 80 a month and your leads are high-intent, per-call pricing means you only pay when the calendar actually fills.

## Does CloseBot work if you don't have a CRM?

No, and this is the part most reviews skip. CloseBot doesn't connect Instagram, WhatsApp or Messenger itself. It answers on whichever text channels your connected account already supports, which usually means SMS, email, web chat, Facebook Messenger, Instagram DM and WhatsApp. The channel connection lives in your CRM; CloseBot rides on top of it. There are native integrations with HubSpot and HighLevel.

For a coach already running GoHighLevel with Instagram and Messenger wired into the conversations inbox, this is a feature. Nothing extra to authorise per channel, and the agent can write fields back, add tags in HighLevel or lists in HubSpot, and book straight onto your calendar.

For a solo coach selling a high-ticket offer through Instagram DMs with no CRM, CloseBot is not a standalone purchase. You'd adopt a CRM first, connect your channels there, then layer the agent on top. That's two subscriptions and a migration before your first automated reply. A DM-native setter is the leaner route in that situation: Setterr connects through Instagram's official login for $250 a month, and Intellicoach does the setup for you, with most coaches live in 24 to 48 hours.

## What the agent actually does in a thread

CloseBot's own framing is the useful one: a chatbot answers questions from a script, an agent reasons about the conversation and takes actions. Concretely, that means replying to a lead, qualifying them against your criteria, working through objections, answering from your knowledge base, following up on a cadence you set, checking calendar availability, booking, cancelling and rescheduling, updating CRM fields, tagging, sending email, and calling outside systems through custom tools.

Two details worth knowing before you build. Conversational rescheduling is switched off by default and has to be turned on in Job Flow Settings, so if you want leads to move their own calls, that's a deliberate step. And the agent uses the contact's timezone from your CRM when it has one, falling back to the source's timezone when it doesn't, which matters if you coach across several countries.

CloseBot also pushes database reactivation hard, and the logic is sound: a dormant list already knows who you are. One published case has Eric McAvoy running a reactivation sprint against 200 to 300 dormant TikTok leads and adding roughly $1,000 in MRR off about $1 of ad spend. That's the brand's own case study, not an independent audit, but reactivation is a genuinely good first project because the audience is warm and the volume is bounded. 👉 [See what a CloseBot agent can do in a thread](https://closebot.com/features/sales-agents?fpr=li87)

## Will it sound like a robot?

The answer depends on what the system reads before it replies, not on how clever the model is.

Setterr imports up to 90 days of your DMs, works booked-first, infers a brief from how you actually sell, and lets you review it before anything goes live. Then it runs in draft mode, where you approve every reply, until you trust it enough to switch to autopilot. One-click takeover works on any thread, and leads who don't fit get a warm answer plus your free resource instead of a calendar link.

Intellicoach writes from your scripts, tone and example messages, keeps every correction as a signal for future replies, and gives you a Test Mode plus protected contacts so the AI never messages friends or existing clients. Its own FAQ is honest about the ceiling: no AI will sound exactly like you without oversight, so read the first conversations and fix what's off.

CloseBot's equivalent is the knowledge base plus your instructions, with the instruction size uncapped on the Agent Node (billed as tokens, as above). Its free plan exists precisely so you can test reply quality on your own leads before paying anything.

## Who shouldn't buy any of this yet

If you're booking fewer than about 10 calls a month from DMs, the math doesn't work at these prices. $24.85 a call on a per-call plan, or $250 flat on a per-conversation plan, is a lot to spend on a problem you can still solve with 30 minutes of inbox time a day. Fix the offer or the lead flow first.

If you need outbound calling rather than DM replies, the rules change. ShowMe combines calls, WhatsApp, Instagram and email under one memory and dials a form submission within about 40 seconds, but it's also upfront that in Spain it only calls individuals Monday to Friday, 9:00 to 21:00, and writes outside those hours. Any calling-led setup needs that kind of check against your local rules.

If you want a fixed published price before you'll get on a call with sales, SetSmart won't give you one either. Its page shows a 4.8/5 Trustpilot score and a claim of being trained on 2.9 million DM conversations, with no pricing on the page, so you can't budget from the site alone.

## Which plan fits your volume

**Under 10 bookings a month, testing:** CloseBot Free at $0 with 100 messages, or Setterr at $250 if you want a DM-native tool with no CRM. Test on your own threads, not on the demo.

**10 to 30 bookings a month, already on HighLevel or HubSpot:** CloseBot Business. Compare the quoted allowance against Intellicoach Core at $497 for 20 calls and Setterr at $250 for 500 conversations, and pick based on whether your constraint is bookings or reply volume.

**30+ bookings a month, or running setters for clients:** CloseBot Agency. Per-message billing you re-bill at your own markup, white-label portal, $5 per extra user, and a 7-day trial to test the client-facing side before you commit.

**Compliance, SLAs or procurement:** CloseBot Growth, quoted per account.

## Two things to get in writing before you pay

**The overage rate, in dollars per message.** CloseBot's wallet-based overage protects you from a surprise invoice, but you still want to know what a top-up costs and whether your Agent Node usage bills as segments or tokens. A tool-heavy agent can burn several segments on a single reply.

**Whether your own conversations count.** Intellicoach's rule is the one to hold everyone else to: a call only counts when the AI was active and the call is confirmed on your calendar inside the billing period, and calls you close yourself don't count against your plan. Ask CloseBot the same question about messages before you sign anything, and ask whether AI provider tokens are included. At CloseBot they aren't.

If you're on a CRM and want to see reply quality on your own leads before spending anything, the free tier is the cheapest test in this category: 100 messages, no commitment, your own threads.

👉 [Build your first CloseBot agent on the free plan](https://closebot.com/plans?fpr=li87)
