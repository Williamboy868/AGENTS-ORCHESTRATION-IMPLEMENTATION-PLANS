# AI marketing and sales department: implementation plan

Dec 31, 2026 · @Williams Adusei

## 1. Purpose and scope

This plan sets up a marketing and sales department in which AI agents do the desk work and people hold the relationships and decisions. It works for any business and any agent harness. Each business completes the profile in section 3, then switches on agents phase by phase.

**In scope:** strategy, marketing, advertising, inbound and outbound sales, customer success, operations, analytics and compliance.

**Reserved for people:** publishing, live client conversations, collecting consent, approving spend and legal sign-off.

## 2. Design principles

1. **Trust before outreach.** Buyers often decide early: in [6sense’s 2026 survey of business buyers](https://www.demandgenreport.com/industry-news/news-brief/6sense-vendors-need-to-be-known-and-preferred-before-the-buying-journey-begins/55214/), groups chose their pre-contact favourite 82% of the time.
2. **Several channels, chosen by audience.** Never depend on paid ads or cold email alone.
3. **The business owns its data and rules.** Harnesses and models are replaceable.
4. **Creation and approval are separate.** No agent approves its own work.
5. **Limits are enforced by the tools,** not only requested in prompts.
6. **Automation is earned.** An approval is removed only when test results and error logs support it.

## 3. Business profile

Complete this before any build. It decides which agents, channels and laws apply.

| Item | Your answer |
| --- | --- |
| Products or services |  |
| Business or consumer buyers |  |
| Countries buyers are in |  |
| Typical sale value and length of sale |  |
| Where the last ten customers came from |  |
| Who answers leads and holds sales calls |  |
| Monthly budget for ads and tools |  |
| Revenue goal and date |  |
| Named legal and data protection owner |  |

## 4. System architecture

Six parts, none tied to a particular framework.

| Part | What to build |
| --- | --- |
| Role cards | One per agent: purpose, inputs, outputs, tools, limits and measures. See the Role cards tab |
| Task record | ID, campaign, sender, receiver, input versions, state, cost, approver |
| Task states | Queued, working, needs approval, done, failed, cancelled |
| Tool interfaces | Your own names, such as send\_email or create\_campaign, with vendor adapters behind them |
| System of record | CRM, consent and opt-out lists, brand facts, claims library, event log |
| Approval gates | Spending caps, consent checks and sign-offs built into the tool layer |

Protocols such as MCP (agent to tool) and A2A (agent to agent) are optional adapters. Before changing a model or harness, rerun a fixed set of sample tasks with expected results.

## 5. Agent team

| Team | Agents | Switch on |
| --- | --- | --- |
| Strategy and operations | Marketing director, market researcher, product marketer, campaign planner, marketing operations, compliance and quality | Phase 2 |
| Creation | Copywriter, designer, video and audio producer, website and search, content and social | Phase 2 |
| First channels and sales | Analyst, public relations, events and community, partnerships, email nurture, inbound sales development, account executive assistant, customer success, marketplaces and tenders | Phase 3 |
| Paid and outbound | Media buyer, outbound sales development | Phase 4 |

Several role cards can run on one model or each on its own.

## 6. Operating workflow

| Step | Lead agent | Person’s gate | Output |
| --- | --- | --- | --- |
| Plan | Marketing director | Approve goals and budget | Quarterly plan |
| Understand | Market researcher, product marketer | Approve position and price | Customer profile, positioning |
| Brief | Campaign planner | Approve campaign | Brief and calendar |
| Create | Creation team | Consent for real faces, voices and stories | Drafts with sources |
| Check | Compliance and quality | Legal sign-off where needed | Pass or fail |
| Release | Channel agent | Publish or approve sending | Live work |
| Capture | Inbound sales development | Reply and talk to the lead | Qualified lead |
| Sell | Account executive assistant | Discovery, demo, negotiation, signature | Won or lost, with reason |
| Keep and grow | Customer success | Client conversations | Renewals, referrals |
| Learn | Analyst | Confirm offline outcomes | Changes to the next plan |

## 7. Channel plan

Pick two or three routes first, based on where past customers came from.

| Route | Use it when | Agent | Speed |
| --- | --- | --- | --- |
| Referrals and existing customers | You already have satisfied customers | Customer success | Fast, limited volume |
| Website, search and AI answers | Buyers research before contact | Website and search | Slow, compounds |
| Content, social and PR | Trust and expertise matter | Content and social, public relations | Slow |
| Partners and resellers | Others already serve your buyers | Partnerships | Medium |
| Events and communities | Buyers gather in known places | Events and community | Medium |
| Paid ads | You can track results and afford testing | Media buyer | Fast, stops with spend |
| Email nurture | People have opted in | Email nurture | Medium |
| Outbound email and phone | Buyers are identifiable and the law allows it | Outbound sales development | Fast to start |
| Marketplaces and tenders | Buyers compare listings or invite bids | Marketplaces and tenders | Varies |

For business-to-business budgets, [Binet and Field’s 2019 research](https://business.linkedin.com/en-uk/marketing-solutions/blog/posts/B2B-Marketing/2019/How-B2B-marketing-really-drives-growth) suggests about 46% on brand building and 54% on immediate response. Treat this as a starting point.

## 8. Implementation phases

Each business sets its own dates. A phase starts when the previous exit test is met.

### Phase 1: Foundation, run by people

- [ ] Complete the business profile
- [ ] Name an owner for the system, the budget and legal matters
- [ ] Write the customer profile, offer and claims library
- [ ] Set up CRM stages, tracking, consent and opt-out records
- [ ] Confirm the law for each target country
- [ ] Record a baseline for leads, sales and costs

**Exit test:** the team can say who buys, why, and how results are measured.

### Phase 2: Creation with agents

- [ ] Choose a harness and build the task record, states and approval gates
- [ ] Connect tools with the least access needed
- [ ] Switch on strategy, operations and creation agents
- [ ] Write sample tasks and expected results
- [ ] Have people review every output and log each error

**Exit test:** drafts need little rework and no unsupported claim passes review.

### Phase 3: First channels and sales support

- [ ] Switch on the agents for the two or three chosen routes
- [ ] Set qualification rules and response-time targets
- [ ] Start inbound handling, proposals and customer success
- [ ] Hold a weekly review of lead quality and lost deals

**Exit test:** every lead is followed up and its source and outcome are recorded.

### Phase 4: Paid and outbound

- [ ] Set hard spending and sending caps, and a stop switch
- [ ] Set up sending domains, authentication and one-click unsubscribe
- [ ] Filter every contact by country rules and the opt-out list
- [ ] Run small tests before raising any cap

**Exit test:** cost per qualified opportunity is acceptable and complaints stay low.

### Phase 5: Scale and automate

- [ ] Remove approvals only for low-risk, reversible steps
- [ ] Audit access, data retention and agent costs
- [ ] Retest before every model or harness change

## 9. Compliance requirements

These block release. Local counsel confirms them for each business; this list is not legal advice.

- **Email consent varies by country.** [Several European countries require prior consent even from businesses](https://dotsland.com/en/b2b-cold-email-europe-by-country/). Iceland [requires it under Article 94](https://www.fjarskiptastofa.is/library?itemid=175f315e-40a7-4b2e-83b0-4c377b96b098), with a limited customer exception.
- **Penalties are large.** UK marketing-rule fines reach [£17.5M or 4% of global turnover](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/02/statement-on-the-commencement-of-the-data-use-and-access-act-duaa).
- **AI must be disclosed where required.** EU transparency duties [apply from 2 August 2026](https://www.goodwinlaw.com/en/insights/publications/2026/08/alerts-technology-dpc-eu-ai-act-transparency-obligations-now-in-force).
- **Email health.** Authenticate sending domains and keep Gmail spam complaints [below 0.3%](https://support.google.com/a/answer/14229414?hl=ense).
- **Truth and rights.** No invented testimonials or results. Get written consent for real faces and voices.
- **Platform rules.** Check each platform’s automation and AI-label rules before launch. LinkedIn actions stay manual.

## 10. Measures and review rhythm

| How often | Review | Measures |
| --- | --- | --- |
| Daily | Alerts | Spend, send health, unanswered leads, failed tasks |
| Weekly | Pipeline | Leads, meetings, lead quality, lost deals |
| Monthly | Channels | Cost per qualified opportunity, conversion, revenue |
| Quarterly | Plan | Customer acquisition cost, retention, budget split, agent cost |

## 11. Risks and controls

| Risk | Control |
| --- | --- |
| False or unlawful content | Claims library, separate review, legal sign-off |
| Runaway spend | Hard caps, alerts, stop switch |
| Blocked email domains or ad accounts | Consent filters, low volume, complaint monitoring |
| Agents acting on planted instructions | Treat outside content as data, limit tool access |
| Personal data leaks | Least access, retention limits, audit log |
| Lock-in to one vendor | Own role cards, data and tool interfaces |
| Poor leads | Weekly sales feedback into targeting |
