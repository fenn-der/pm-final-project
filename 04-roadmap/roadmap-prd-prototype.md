# Roadmap, PRD & Prototype

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A frontline fleet coordinator who runs the daily dispatch workflow: assigning routes, logging compliance checks, handing over the shift and filing the daily report. In M2 I framed them as a dispatcher focused on mid-shift route changes. The M3 data kept the same person but moved the focus to the admin steps around dispatch.
- **Primary success metric (M3), your leading indicator:** Share of coordinators who complete compliance logging each day, from 48% to 60% (a 25% increase), measured over a 4-week pilot covering day and night shifts.
- **Moment of misery (M2), the specific friction blocking the goal:** Logging compliance checks takes coordinators 14.6 minutes against a 3-minute benchmark. It is the biggest drop-off in the daily workflow (71% assign routes, only 48% log compliance) and coordinators rate it 2.2/5. In M2 I placed the misery in route-reassignment lag (UXR-02, BUG-2044), but coordinators rate core dispatch 4.1, so the real friction is the admin work around it.
- **Guardrail metric (M3), what must not drop or break:** Manager CSAT for compliance stays at 3.9 or above, so simplifying the coordinator side doesn't cost managers the compliance records they rely on.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** B1, B2, B6. B1 is the obvious one: it goes straight at the 14.6-minute compliance step behind my primary metric. B2 because the daily report is the last admin step coordinators drop (only 18% file it), and auto-filling it looks cheap if the data is already in the system. B6 because route changes that take 10–15 minutes to reach drivers were the strongest pain in my M2 interviews (UXR-02, BUG-2044), and push alerts feel like a small build.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** B1, Effort 3 to 2. I scoped the MVP to pre-fill only from data RouteLogic already holds (vehicle and driver records and today's routes) and left telematics integration out. That slice still attacks the 14.6-minute step and is far more likely to ship within a 4-week pilot with two engineers. I'd confirm the effort estimate with engineering. I kept B6 low but corrected the rationale: it isn't only a driver feature, but nothing about it moves compliance completion.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No. It scored the Fleet Analytics Manager View (B8, Sales) at Value 1 and cut it. The over-valuing came from me: I picked B6 as a quick win because route-change lag was the strongest pain in my M2 interviews, but my M3 data showed coordinators rate core dispatch 4.1, and B6 does nothing for compliance logging.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Not against my primary metric. The funnel also shows coordinators dropping at the shift handoff (31%) and the daily report (18%), and the AI scored B3 and B2 low because they come after compliance. That's correct for this pilot, but they are real problems, so I'm keeping them in Later rather than cutting them, to rescore once the pilot shows whether compliance completion moves.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** B1 One-Click Compliance Checklist, scoped to pre-fill from data RouteLogic already holds, with coordinators confirming or correcting each value. If capacity allows, B5 Step Progress Indicator, because it costs days and sits in the same workflow. Nothing else competes for the 4 weeks.
- **What I cut, and the “no” I’m protecting the scope from:** Cut: B8 Fleet Analytics Manager View, B4 Mobile-First Dashboard, B6 Driver Alert Notifications and B7 Contextual AI ETA Display. The "no" I'm protecting is to anything that doesn't move compliance completion in this pilot, including the Sales request for a manager dashboard and my own attachment to the route-change problem from Module 2.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://product-school-prototype.lovable.app

- **Roadmap screenshot:** https://github.com/user-attachments/assets/c72857c6-91f0-4a72-8f50-da1c3413bff2 (interactive version: [roadmap.html](roadmap.html))

## PRD highlights
Full PRD: [prd.md](prd.md). Lab 2 answers: [prd-and-prototype.md](prd-and-prototype.md).
- **Must-haves:** only vehicles on today's routes; record items pre-filled from vehicle and driver records with their source; tyres, lights and damage start blank with one-tap pass or fail; flagged records can't be bulk-confirmed; submission writes to the existing compliance log.
- **Key decision:** "one-click" never means guessing. Observations are never carried over, and a missing record stays empty.
- **What the prototype revealed:** confirming six vehicles one by one was slow, so I added "Confirm all ready vehicles", limited to vehicles whose checks were already marked Pass.
- **Clickable prototype:** https://product-school-prototype.lovable.app

