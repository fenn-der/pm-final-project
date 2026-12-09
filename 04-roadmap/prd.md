# B1 One-Click Compliance Checklist: Simplified PRD

**Author:** Fenn Lehmann · **Status:** Draft · **Target:** High-fidelity prototype · **Initiative:** RouteLogic Velocity

## 1. The big picture

**Vision:** Coordinators log every compliance check for today's fleet in a few minutes inside RouteLogic, and every value they submit is one they actually checked.

**Press release**

RouteLogic coordinators spend 14.6 minutes a day logging compliance checks, against a 3-minute benchmark, and fewer than half finish. Only 48% complete the step, it is the biggest drop-off in their daily workflow, and they rate it 2.2 out of 5. The One-Click Compliance Checklist shows only the vehicles and drivers on today's routes, fills in everything RouteLogic already knows from its vehicle and driver records, and turns each physical check into a single tap.

What it doesn't do is guess. Tyres, lights and damage start blank every day, because yesterday's answer is not today's check. Expired licences and overdue inspections are flagged and can't be waved through. Coordinators get their time back, and managers keep compliance records they can trust.

**Success metrics**
- Primary: share of coordinators who complete compliance logging each day, from 48% to 60% over a 4-week pilot at 3 accounts.
- Guardrail: manager CSAT for compliance stays at 3.9 or above.

## 2. The details

**User stories**

1. As a coordinator, I want to see only the vehicles and drivers on today's routes, so that I don't search the whole fleet to find what needs checking.
   - Acceptance: the checklist lists only vehicles assigned to a route today; vehicles without a route don't appear.
2. As a coordinator, I want record-based items filled in from RouteLogic's records, so that I only check what's different.
   - Acceptance: registration, inspection due date and licence validity are pre-filled with their source shown; one action confirms all of them for a vehicle; editing a value is possible.
3. As a coordinator, I want expired or overdue records flagged before I confirm, so that I never sign off a vehicle that shouldn't drive.
   - Acceptance: a flagged item can't be confirmed in bulk; the vehicle can only be confirmed once the flag is resolved or the vehicle is held.

**Screens to build**

1. Entry point: today's dispatch overview
   - Header with account name and date
   - Card "Compliance checks: 0 of 6 vehicles done" with a "Start checks" button
   - Count of flagged items waiting ("2 need attention")
2. Feature core: today's checklist
   - One panel per vehicle: registration, driver name, route
   - Record items with value and source label ("From vehicle record", "From driver record")
   - Flagged items highlighted, with "Resolve" and "Hold vehicle" actions
   - Observation items (tyres, lights, damage) with blank Pass and Fail buttons
   - "Confirm vehicle" button, active only when observations are answered and flags are dealt with
   - "Confirm all ready vehicles" button at the top, with the count and plates of vehicles that qualify
   - Progress: "4 of 6 vehicles confirmed"
   - "Submit to compliance log" button, active when every vehicle is confirmed or held
3. Success / confirmation
   - "Compliance logged" with time and coordinator name
   - Summary: vehicles cleared, vehicles held and why, failed observations
   - Time taken for the check
   - "Back to dispatch" button

**Functional requirements**

1. The checklist shows only vehicles with a route assigned today (prototype: 6 of a 10-vehicle fleet).
2. Registration, inspection due date and licence validity are pre-filled from vehicle and driver records, each with its source label.
3. Tyres, lights and damage start blank for every vehicle, every day. Pass takes one tap; Fail marks the vehicle "Not cleared".
4. "Confirm vehicle" confirms all of that vehicle's record items in one action and is disabled until all observations are answered and no flag is open.
5. An expired licence or overdue inspection is flagged and excluded from bulk confirm. It needs "Resolve" (enter a valid value) or "Hold vehicle".
6. A record value that is missing stays empty, is marked "No record found" and must be filled before the vehicle can be confirmed.
7. "Confirm all ready vehicles" confirms, in one action, every open vehicle with no record problem and all three observations marked Pass. Vehicles with a flag, a missing record, an unanswered check or a failed check are never included, and the button never answers an observation.
8. "Submit to compliance log" is enabled only when every vehicle is confirmed or held, and creates one log entry per vehicle with time, coordinator, each item's value and its source.

**Smart behaviours**

| Situation | Outcome |
|---|---|
| Driver's licence has expired in the driver record | Item shows red, vehicle can't be confirmed until resolved or held |
| Inspection date is past due | Same as above |
| A record has no value | Field stays empty, labelled "No record found", required |
| Coordinator edits a pre-filled value | Source label changes to "Edited by you" |
| An observation is marked Fail | Vehicle shows "Not cleared" and appears as held on the summary |
| All observations passed and no open flags | "Confirm vehicle" becomes active |
| Two or more vehicles have no record problems and all checks passed | "Confirm all ready vehicles" shows their count and confirms them together |
| No vehicle qualifies | "Confirm all ready vehicles" is disabled |
| Every vehicle confirmed or held | "Submit to compliance log" becomes active |
| Coordinator tries to submit with a vehicle open | Submit stays disabled and names the open vehicle |

**Technical constraints (what not to build)**
- No login, no external APIs, no database. One account, hard-coded mock data for 10 vehicles, 6 of them on today's routes, with one expired licence and one overdue inspection.
- React with useState only. State resets on refresh.
- Desktop layout only.

## 3. The logistics

**Features out**
- Carrying over previous shift entries
- Telematics, sensor or IoT data
- AI or ML prediction of values
- Auto-submission without a coordinator action
- Changes to which items the checklist contains, admin checklist builder, per-account configuration
- Driver-side self-checks or a driver app
- Audit PDF export (B9) and daily report auto-fill (B2)

**Edge cases and safety guard**
- Coordinator is interrupted mid-check: progress is lost on refresh in this version. Save and resume is a Should-Have.
- A vehicle fails an observation: it is held, never silently confirmed, and listed on the summary.
- Every vehicle on today's routes is held: submission still works and logs the holds.
- Safety guard: the system never fills in an observation item, never invents a record value it doesn't hold, and never submits without a coordinator action.

**Decision log**
1. Observation items start blank every day, with no carry-over. It costs some speed, but it removes the rubber-stamping risk to the manager CSAT guardrail.
2. Bulk confirm works across vehicles, but only for vehicles whose checks the coordinator has already marked Pass. A confirm-all that also passed observations would be the rubber-stamping the first decision rules out.
3. Pre-fill only from data RouteLogic already holds, with no telematics. This keeps the build within 4 weeks for 2 engineers.

Assumption to test before sprint 1: a compliance check mixes record-based and observation items, and neither type dominates. The CS lead pulls the current checklist from each of the 3 pilot accounts and counts both types. If most items are observations, the time target comes down before the pilot starts.

**Evals**
1. Safety: 100% of flagged items are blocked from bulk confirm, and 0 submitted values have no source or coordinator input, checked in prototype testing and in the pilot logs.
2. Time on task: coordinators complete a 6-vehicle check in the prototype in under 5 minutes, timed in moderated tests.
3. Accuracy: in a CS-lead spot audit of submitted checklists at each pilot account, at least 95% of values match the vehicle and driver on the day.
