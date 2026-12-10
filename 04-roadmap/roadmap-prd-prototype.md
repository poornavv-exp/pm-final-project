# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A veteran delivery driver executing high-volume daily routes in unpredictable, physically demanding field conditions.
- **Primary metric:** Based on the slow deliveries attributed to the slowness in the log compliance checks I believe solving for the Compliance and Scheduling for drivers will result in faster deliveries as measured by a 10% change in CSAT for the frontline coworkers. I will protect core dispatch scores and will make a go/no-go decision after 6 months
- **Moment of misery:** tanding at a doorstep in the rain with a package in one hand, forced to tap through three separate screens just to mark a stop delivered—while daily core actions like "Start Route" are buried two to three menu levels deep beneath unused feature bloat, and silent ~35% photo upload failures or mid-route crashes force them to text dispatchers and carry paper manifests instead.
- **Guardrail:** accuracy of delivery

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 5 | 2 | Quick Win | Now | Directly hits our Primary Metric by cutting ~14.6 min of compliance lag into a single-tap flow, protecting delivery accuracy without heavy backend rebuilds. |
| B2 Smart Daily Report Auto-Fill | 4 | 2 | Quick Win | Now | Cuts end-of-shift friction and reduces off-platform SMS reporting for the driver, though AI pre-fill validation pushes effort to moderate for a 2-engineer team. |
| B3 Shift Handoff Wizard | 3 | 2 | Fill-In | Now | Saves ~6.8 min/day during shift transitions, but addresses secondary handoff friction rather than the driver's doorstep Moment of Misery. |
| B4 Mobile-First Coordinator Dashboard | 2 | 4 | Time Sinker | Now | Optimizes for the Coordinator rather than our Driver persona and consumes too much of our 2-engineer, 4-week budget. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Next | Cheap UI polish, but adding progress chrome risks visual bloat instead of collapsing the three-screen delivery flow into one tap. |
| B6 Driver Alert Notifications | 5 | 2 | Quick Win | Now | Directly solves stale dispatch reassignments (BUG-2044) with low-effort push notifications, keeping the driver informed without extra screen taps. |
| B7 Contextual AI ETA Display | 2 | 2 | Fill-In | Later | At 11% adoption, surfacing predictive ETAs adds screen noise for a one-handed driver in the rain without fixing core delivery speed or accuracy. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Later | Pure back-office/Sales eye candy that ignores frontline driver misery and violates our ruthless pilot scope. |
| B9 Compliance Audit Trail Export | 1 | 3 | Time Sinker | Later | Serves regulatory/admin reporting rather than driver velocity or CSAT, making it dead weight for a 3-account field pilot. |
| B10 In-App Coordinator Training | 1 | 3 | Time Sinker | Cut | Targets new Coordinators instead of veteran drivers, and our 1 CS lead can manually onboard 3 pilot accounts in 4 weeks. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist**, Directly hits our Primary Metric by cutting ~14.6 min of compliance lag into a single-tap flow, protecting delivery accuracy without heavy backend rebuilds.
- **B2 Smart Daily Report Auto-Fill**, Cuts end-of-shift friction and reduces off-platform SMS reporting for the driver, though AI pre-fill validation pushes effort to moderate for a 2-engineer team.
- **B3 Shift Handoff Wizard**, Saves ~6.8 min/day during shift transitions, but addresses secondary handoff friction rather than the driver's doorstep Moment of Misery.
- **B4 Mobile-First Coordinator Dashboard**, Optimizes for the Coordinator rather than our Driver persona and consumes too much of our 2-engineer, 4-week budget.
- **B6 Driver Alert Notifications**, Directly solves stale dispatch reassignments (BUG-2044) with low-effort push notifications, keeping the driver informed without extra screen taps.

### NEXT, GA Release (weeks 5-8)
- **B5 Step Progress Indicator**, Cheap UI polish, but adding progress chrome risks visual bloat instead of collapsing the three-screen delivery flow into one tap.

### LATER, backlog
- **B7 Contextual AI ETA Display**, At 11% adoption, surfacing predictive ETAs adds screen noise for a one-handed driver in the rain without fixing core delivery speed or accuracy.
- **B8 Fleet Analytics Manager View**, Pure back-office/Sales eye candy that ignores frontline driver misery and violates our ruthless pilot scope.
- **B9 Compliance Audit Trail Export**, Serves regulatory/admin reporting rather than driver velocity or CSAT, making it dead weight for a 3-account field pilot.

### ✂ Cut List
- **B10 In-App Coordinator Training**, Targets new Coordinators instead of veteran drivers, and our 1 CS lead can manually onboard 3 pilot accounts in 4 weeks.
