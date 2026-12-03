# AI Sales Agent: What It Replaces, What It Costs, and Which CloseBot Plan Fits Your Lead Volume (Full Plan and Overage Breakdown)

An AI sales agent covers the stretch between a lead appearing and a meeting landing on a calendar. It opens the conversation, answers product questions, works out whether the person is a fit, books the call, and records what was said. Negotiation and closing stay with your reps.

What follows is the practical version: which steps the category genuinely handles, what has to be in place before you switch one on, how CloseBot's three plans differ, and what your monthly bill looks like once message overage and your own model API keys are counted. CloseBot is the product this article is built around, and its public pages publish message allowances and per-message rates rather than the Business and Agency subscription fees, which show up in-app at checkout.

> **Quick pick:** Test on the **Free plan** (100 messages a month, free forever at that volume) if you are one person handling a small lead flow. Move to **Business** (500 included messages, ceiling you can raise) once the agent is doing real qualification and booking inside your CRM. Agencies reselling done-for-you agents want **Agency** (white-label portal, re-billing, flat $0.012 per message). 👉 [Compare the current CloseBot plans and message ceilings](https://closebot.com/plans?fpr=li87)

## All CloseBot plans at a glance

| Plan | Best for | Price and billing | Messages included | Start |
| --- | --- | --- | --- | --- |
| **Free** | Trying the builder, one-person businesses, low volume | $0, no commitment, free forever while you stay at or under the cap | 100/month, then $0.08 per message | [Start on the Free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running lead qualification and booking in their CRM | Monthly subscription, fee shown in-app; messages included up to the ceiling, overage drawn from a prepaid wallet | 500/month, ceiling can be raised monthly | [Compare Business and Agency side by side](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies building done-for-you agent services to resell | Monthly subscription plus a flat $0.012 per message you can re-bill to clients; 7-day trial available | Up to 100k AI replies on the published feature list | [Start the 7-day Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Features CloseBot lists across the paid tiers include unlimited team seats, unlimited training uploads, advanced agent actions, 15+ templates (50+ extra on the higher tier), 24/7 human support, and, on Agency, a white-label client portal and full cost re-billing.

The subscription line is only one part of the bill. These are the metered pieces:

| Cost item | Rate | What it means in practice |
| --- | --- | --- |
| Free plan overage | $0.08 per message past 100 | 300 messages in a month costs $16 in overage |
| Business plan overage | 2× the normal per-message rate, pulled from your wallet | Going over the ceiling is deliberately more expensive than raising it |
| Agency messages | $0.012 flat per message | Designed to be marked up and re-billed |
| Knowledge library storage | 1MB included, then $0.10–$3.00 per MB per month | Charged on text only; 1MB is roughly 1,000 pages, and video is billed on its transcript |
| Model tokens | Billed by OpenAI or Anthropic to your own API key | CloseBot V2 requires your own key and does not cover provider costs |

That last row is the one people miss when they compare headline prices. The agent's reasoning runs on your model account, so a chatty agent with a long knowledge base costs more even at an identical message count.

## What an AI sales agent actually takes off your plate

The work breaks into nine steps: understand what you sell, define who you sell it to (industry, size, role, pain), find and rank those people, write personalized messages, hold the conversation including objections and follow-ups, qualify on interest, budget and timing, book the meeting or close, log every touchpoint, then compare which messages and audiences converted and propose changes.

Two shapes of deployment cover most of that. Outbound prospecting replaces SDR activity on B2B networks or email, and the number that matters is meetings with decision makers, not messages sent. Inbound chat sales runs where buyers already message you, on Instagram, Facebook Messenger and WhatsApp, and the number that matters is deals closed and leads that did not slip away at 11pm.

Salesforce's own guide lists the adjacent jobs teams hand over: nurturing every inbound lead including the ones nobody had time for, personalized outreach at volume, buyer roleplay and rep onboarding, quote and invoice generation under set guardrails, and partner onboarding. Coaching and roleplay are the underrated item on that list, because a new rep can run fifty practice calls before touching a live prospect.

If your flow is "ad or form fill, then a conversation, then a booked call," the agent covers the middle. If your flow is "trade show, then a six-month relationship built by the founder," it covers almost nothing. 👉 [See which agent actions CloseBot supports for your flow](https://closebot.com/plans?fpr=li87)

## What has to exist before you switch it on

Deployment follows five steps, and skipping any of them shows up as bad output within a week:

1. Pick a prebuilt agent or build a custom one, then finish every setup step rather than half of them.
2. Define the agent's role and the data it can use, and write its instructions in plain language.
3. Set guardrails covering compliance and what it may say about pricing, discounts and commitments.
4. Upload source material: product documents, FAQs, industry one-sheeters. Vague inputs produce confident nonsense.
5. Test the outputs, confirm they route to the right place at the right time, then go live.

The other precondition is CRM connectivity. Microsoft's Sales agent will not produce tailored insights until you connect Dynamics 365 Sales or Salesforce, and CloseBot's native integrations are HubSpot and HighLevel. If your pipeline lives somewhere else, ask how the connection is built before you pay, because an agent that cannot see deal stage cannot qualify against it.

Budget a few hours for step 4. It is the difference between an agent that answers "do you integrate with X" correctly and one that invents an integration.

## Chatbot, copilot, agent: the difference shows up in your bill

A pre-generative chatbot followed scripts, personalized poorly, and existed mainly to deflect support questions. A copilot suggests a draft and waits for a human. An agent is proactive and autonomous: it executes multi-step tasks, escalates what it cannot handle, and depends on your business data to act at all.

That distinction decides what you are buying. A copilot makes your existing reps slightly faster. An agent changes how many conversations happen without hiring.

Where the main alternatives sit, based on their own documentation:

- **Salesforce Agentforce** bundles prebuilt agents for prospecting, engagement, pipeline management, coaching, quoting and partner success, and depends on your Salesforce data plus its trust and reasoning layers. Pricing is not published; Salesforce says cost depends on business needs, conversation volume and integration depth. Its published customer example (Asymbl) claims $575,000 saved in hiring costs and a 427% lift in prospect engagement, which is a vendor claim without a stated methodology.
- **Microsoft Sales agent** pushes CRM insights into Outlook and Teams: meeting recaps, action items, email drafts, next-step suggestions. It needs a Microsoft 365 admin to install, is not available for Dynamics 365 Customer Engagement on-premises, is unsupported in GCC including USG and DoD, and is unavailable in China, Russia, Myanmar, the Palestinian Authority, Saint Helena, Ascension and Tristan da Cunha, and Timor-Leste. CRM permission changes can take up to 15 minutes to reflect in Teams.
- **Gong** captures and analyzes every call, email and meeting, then turns it into deal insight and coaching. Excellent at telling you why a deal stalled, not built to book the meeting in the first place.
- **Zoho CRM (Zia)** is an embedded assistant with text and voice interaction. Reviewers call it good value and easy to use, with a learning curve for non-technical users.
- **G2 AI Sales Agent** is in open beta, needs at least 10 pieces of training content, and runs on your site or G2 profile. G2 claims chatters are 30x more likely to book a demo and cites one customer at 70x annual ROI, both vendor figures.

Theos positions itself on B2B social channels plus Instagram, Facebook and WhatsApp through Meta's official APIs, with 19 languages and phone-based approval. Useful reference point if multilingual social selling is the core requirement.

## The real monthly cost of CloseBot

Add four lines: subscription, messages past your ceiling, knowledge storage, and model tokens.

A solo operator on Free having a busy month at 300 messages pays $16 in overage and nothing else beyond their OpenAI or Anthropic usage. The same volume fits comfortably inside Business, where messages up to 500 are part of the subscription and overage is charged at 2× from a prepaid wallet, so the incentive is to raise the ceiling rather than absorb overage.

An agency running 20,000 messages a month pays $240 in message costs at $0.012 and re-bills it, which is the point of the Agency tier: the message line becomes a client invoice rather than your expense.

One billing detail deserves attention before you scale. A message normally bills as one segment. Switch a step to the Agent Node, which unlocks larger instruction sizes and many tools, and that step bills token costs instead, so a single reply can consume several segments. Teams that enable the Agent Node everywhere and then wonder why usage tripled have usually done it on steps that did not need it. 👉 [Check current plan pricing and overage rules before you set a ceiling](https://closebot.com/plans?fpr=li87)

## Where CloseBot is the wrong purchase

Four situations where you should keep your money:

**You want a FAQ bot.** If the job is answering "what are your hours" on a website, a $19 widget does it. You are paying for qualification, objection handling and calendar booking.

**Your average deal is very small.** At a $30 average order, an agent plus model tokens plus your setup time rarely pays back, no matter how good the conversations are.

**Every deal runs through the founder's relationships.** Agents qualify and book; they do not carry a relationship. If buyers choose you because of who you are, automate the scheduling around that and leave the selling alone.

**Your stack is neither HubSpot nor HighLevel.** CloseBot's native integrations are those two. Reviewers on G2 and Software Finder praise how deeply it uses GoHighLevel custom values, and one lists "wish it supported more platforms beyond GHL" as a drawback. Connecting a different CRM is possible but becomes a project.

Attribution is the other complaint worth knowing about. One reviewer notes difficulty separating bot-booked appointments from human-booked ones, which matters if you report on channel performance. Set that reporting expectation early.

## FAQ

**Can an AI sales agent replace an SDR?**
It replaces the activity, not the judgment. Prospecting, first response, qualification and booking are automatable. Account strategy, pricing exceptions and negotiation are not. Teams typically keep the same headcount and point it at more conversations.

**How long until the first booked meeting?**
Depends on lead flow, not the tool. An inbound flow with existing traffic can book within days of go-live. Outbound needs list building, message testing and follow-up cycles first. Ask any vendor for the median time to first meeting, not the best case.

**Is it safe to let an agent message from my accounts?**
Insist on your own accounts and official APIs. On WhatsApp, Instagram and Messenger that means Meta's official APIs rather than unofficial automation, which is what keeps accounts from being restricted. Then set the control level: approve every reply, auto-reply, or draft-only, with a phone alert and manual takeover available.

**Does it handle multiple languages?**
CloseBot's language coverage is not published as a fixed count, so test it on your actual languages before committing. Some competitors publish specific numbers, such as 19 languages, which makes comparison easier.

**Will it work with my CRM?**
HubSpot and HighLevel natively. Anything else needs a conversation about API access and webhooks before you sign up, and that answer should come in writing.

## How to decide

Running inbound leads through HubSpot or HighLevel with more than a handful of conversations a week: start on Free to prove the conversation quality, then move to Business and set the ceiling above your real monthly volume rather than paying 2× overage.

Running an agency that sells marketing services: Agency pays for itself the moment you re-bill $0.012 per message to two clients, and the white-label portal is what lets you charge for it.

Just curious whether the category works for you: stay on Free at 100 messages until you have a month of real transcripts to read. The transcripts tell you more than any demo.

Two things to confirm before you enter a card: how the prepaid wallet behaves when it runs low (reviewers have asked for clearer low-balance warnings, so set auto-reload on day one), and whether the 7-day Agency trial converts to monthly billing at the rate you expect. The Free plan has no trial clock, which makes it the lower-risk place to start.

👉 [Pick a CloseBot plan and start building your first agent](https://closebot.com/plans?fpr=li87)
