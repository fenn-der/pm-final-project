# PRD & Prototype Sprint (Module 4)

Full PRD: [prd.md](prd.md)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B1 One-Click Compliance Checklist: collapses the 14.6-minute compliance step into a smart, pre-filled form that coordinators review and confirm.
- **My finalized Must-Haves (after overriding the AI):**
  1. The checklist shows only the vehicles and drivers on today's assigned routes.
  2. Record-based items (registration, inspection due date, licence validity) pre-fill from vehicle and driver records.
  3. Observation items (tyres, lights, damage) start blank and take one tap to pass or fail. They are never carried over.
  4. One action confirms all pre-filled record items for a vehicle; the coordinator edits only the exceptions.
  5. Items flagged by the records, such as an expired licence or an overdue inspection, can't be bulk-confirmed and need an explicit action.
  6. Submitting writes to the existing compliance log in its current format, so manager reporting keeps working.
- **What I demoted from Must → Should/Won’t, and why:** I cut pre-filling from the previous shift's entries and moved it to Won't. Carrying over yesterday's tyre or damage check is exactly the rubber-stamping that would put my manager CSAT guardrail at risk, and once observations start blank and record items come from the records, carry-over has nothing left to do. I also moved time-on-task and edit-rate tracking from Must to Should. My primary metric, daily completion, comes from the existing compliance log, so the feature works and can be measured without it. Record quality is checked instead by the CS lead spot-auditing submitted checklists during the pilot.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** That "one-click" must never mean guessing. A brief saying "pre-fill the compliance checklist" would let the system carry over yesterday's tyre or damage check, which is rubber-stamping and puts the manager CSAT guardrail at risk. My PRD separates record items, which pre-fill from RouteLogic's records, from observation items, which start blank every day. It also blocks expired or overdue records from bulk confirm and leaves any missing record value empty instead of filling it in.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** Clicking through, confirming six vehicles one by one felt slow, even with each vehicle's records confirmed in one action. My PRD only allowed bulk confirmation within a vehicle, not across vehicles. I added "Confirm all ready vehicles", but limited it to vehicles whose records are fine and whose checks I've already marked Pass. A version that also passed the observations would have been faster, but it would have reintroduced the rubber-stamping my decision log rules out.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://product-school-prototype.lovable.app
