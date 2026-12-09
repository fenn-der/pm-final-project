# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | B1 One-Click Compliance Checklist. |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, B1 changes a daily workflow for existing customers. Coordinators already open RouteLogic every day (94% load the fleet view), so the job is getting them to finish compliance in the product, not making them aware of it.
- **Target audience:** Coordinators who assign routes at existing accounts (71% of coordinators), starting with accounts at risk of churning, including our largest account. Second audience: their ops managers, who buy the product and rely on the records.

## Launch Tier
- **M, Targeted**, Reaches every coordinator who assigns routes and affects renewals where complexity drives churn, but it improves an existing workflow for existing customers, so no press or paid media. It's a launch, not a quiet release: coordinators who don't know why checks start blank will distrust it, and managers need to know their reports still work.

## Channels
1. **Owned:** In-app walkthrough on first use of the new checklist, plus a banner on the dispatch overview. Coordinators are in the product daily.
2. **Owned:** CS-led rollout per account: email and a 20-minute briefing for the ops manager before their coordinators get the feature.
3. **Earned:** Case study from the pilot accounts, shared by CS with other accounts' ops managers and used in renewal talks.

## Enablement & Assets
A CS and Support brief covering what changed, what didn't (checklist items, log format, manager reports) and objections ("Where are my other vehicles?", "Can I pre-pass tyres?", "A record is wrong"). Assets: a manager one-pager, a 2-minute demo video from the prototype, walkthrough copy and a Support FAQ.

## Ownership, Budget & Timeline
- **Ownership & budget:** Me: plan, enablement brief, dashboard, go/no-go. CS lead: rollout order, manager briefings, FAQ, case study. Designer: walkthrough, banner, one-pager. Engineer 1: feature-flag rollout by account. Engineer 2: launch dashboard. No paid media. Gaps: one CS lead limits rollout speed, nobody owns video and case study editing, and the re-inspections need time from customers' fleet supervisors.
- **Timeline:** Phase 1 (weeks 1 to 4): M5 pilot at 3 accounts, go/no-go on the fixed read date. Phase 2 (weeks 5 to 8): rollout account by account behind a feature flag, at-risk accounts first, each after a manager briefing. Phase 3 (weeks 9 to 16): weekly dashboard review, case study shared, B2, B3 and B9 rescored.

## Success Metrics
- **Metrics:** Daily compliance completion from 48% to 60% within 8 weeks of each account's launch. Share of route-assigning coordinators using the new checklist 4+ days a week (target set after the pilot). Median time per check from 14.6 to under 5 minutes. Guardrails: the fail-mark rate stays at least half of each account's pre-launch level, and manager CSAT for compliance stays at 3.9 or above.
- **Bad signal to watch for:** High adoption with flat completion means the physical checks, not the form, are the bottleneck. Completion up while the fail-mark rate collapses means rubber-stamping, so remove bulk confirm. Low adoption at one account means an enablement gap there.
- **Likely post-launch decision:** Iterate. The pilot is directional and accounts will differ, so I'd change one variable at a time, starting with onboarding at lagging accounts. Double down if completion stays above 60% for four weeks with both guardrails intact.

## Launch assumption

The M5 experiment hasn't run yet, so this plan assumes the Ship outcome: daily compliance completion up at least 12 points over the control group with the fail-mark rate held. If the result is "ship without bulk confirm", the plan stays the same minus bulk confirm in the walkthrough and assets. Because three accounts only give a directional result, the general release rolls out account by account so evidence keeps building.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Daily compliance completion | 48% | 60% | 8 weeks after each account's launch |
| Weekly adoption (4+ days a week) | 0% | Set after the pilot | Weekly, from launch |
| Median time to complete the check | 14.6 min | Under 5 min | Weekly, from launch |
| Fail-mark rate (guardrail) | Each account's pre-launch level | At least half of baseline | Weekly |
| Manager CSAT for compliance (guardrail) | 3.9 | 3.9 or above | Quarterly survey |
