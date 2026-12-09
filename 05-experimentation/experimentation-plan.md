# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1 One-Click Compliance Checklist: shows only vehicles on today's routes, pre-fills record items from vehicle and driver records, keeps tyres, lights and damage blank for a one-tap pass or fail, and lets coordinators confirm all ready vehicles together. |
| Persona | Frontline fleet coordinator who runs the daily dispatch workflow: assigning routes, logging compliance checks, handing over the shift and filing the daily report. |
| Expected outcome | More coordinators complete their daily compliance logging inside RouteLogic instead of dropping out after route assignment. B1 only reaches the 71% who assign routes, so the 12-point target is demanding. Secondary metric: median time to complete the check. |
| Primary success metric | Daily compliance completion: the share of all coordinators who log compliance each day. |
| Baseline rate | 48% (71% assign routes, 48% log compliance). |
| Guardrail metric | Fail-mark rate per arm: the share of vehicles marked Fail on tyres, lights or damage. This replaces manager CSAT from Module 3 during the test, because managers see both arms and CSAT can't be split between them. Manager CSAT at 3.9 or above stays the guardrail once B1 rolls out. |
| Guardrail boundary | The variant's fail-mark rate stays at least half of the control's. A sharper drop suggests coordinators are passing vehicles without checking them, and we investigate. |
| Second guardrail | Same-day re-inspection of 5 vehicles marked Pass per arm each week, by someone who doesn't know which arm they came from. Any vehicle found failing a check it passed triggers an investigation. |
| Minimum Detectable Effect | 12 percentage points more than the control group (48% to 60%). |
| Sample size per arm | About 270 coordinator-days (80% power, p < 0.05). Days from the same coordinator aren't independent, so that is roughly 14 coordinators per arm before adjusting for clustering, and several times more after it. Three accounts are unlikely to provide that, so the pilot gives a directional result. A conclusive test needs more accounts. |
| Traffic split | 50/50, randomised by coordinator within each account. |
| Test duration | A fixed 4 weeks with no early look at results. Week 1 is reported separately because of novelty effects. |
| Significance threshold | p < 0.05 |

## Control vs. Variant
- **Control (A):** Today's compliance checklist. Coordinators find each vehicle themselves and enter every value by hand. It takes 14.6 minutes against a 3-minute benchmark, only 48% complete it, and coordinators rate it 2.2 out of 5.
- **Variant (B):** The B1 checklist as specified in the PRD: only vehicles on today's routes; registration, inspection due date and licence validity pre-filled with their source; tyres, lights and damage blank with one-tap pass or fail; expired or missing records flagged and excluded from bulk confirm; "Confirm all ready vehicles" for vehicles with no record problems and every check passed; submission to the existing compliance log in its current format.
- **Held constant (isolation check):** The rest of the app, route assignment and the optimizer, the checklist's items, shift handoff, the daily report, the compliance log format and manager reporting. B5 Step Progress Indicator is held back until the test ends. Both arms get the same support from the CS lead. Variant coordinators also get a short introduction to the new checklist, which counts as part of the treatment. We log how often bulk confirm is used and the time spent per vehicle, so we can see which part of B1 drives the result.

## Before the pilot
The CS lead and I observe 5 to 6 coordinators at our largest account doing their compliance check and time where the 14.6 minutes go. If most of it is physical checks rather than finding vehicles and entering data, B1 is the wrong fix and we stop before building. The largest account is one of the 3 pilot accounts.

## Hypothesis
I believe that the B1 One-Click Compliance Checklist for frontline fleet coordinators will result in more coordinators completing their daily compliance logging inside RouteLogic, as measured by a 12-percentage-point lift in daily compliance completion over the control group within 4 weeks. We will protect the variant's fail-mark rate throughout the test.

## Shipping criteria
- **Ship** if completion rises at least 12 points more than in the control group at p < 0.05, and the variant's fail-mark rate stays at least half of the control's after 4 weeks.
- **Ship without bulk confirm and retest** if completion improves but the fail-mark rate breaks its boundary or the re-inspection finds vehicles passed without being checked.
- **Iterate** if the lift is positive but below 12 points, using median time to decide what to change.
- **Investigate** if results differ sharply between the 3 accounts.
- **Kill** if completion shows no lift or falls.
- The read date is fixed at the end of week 4, with no results reviewed before then.
