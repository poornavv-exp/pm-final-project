# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A veteran delivery driver executing high-volume daily routes in unpredictable, physically demanding field conditions.
- **Goal, what is this user ultimately trying to achieve?:** Complete stops rapidly and log delivery proof effortlessly in the app so they can maintain route velocity and move on to the next doorstep.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Standing at a doorstep in the rain with a package in one hand, forced to tap through three separate screens just to mark a stop delivered—while daily core actions like "Start Route" are buried two to three menu levels deep beneath unused feature bloat, and silent ~35% photo upload failures or mid-route crashes force them to text dispatchers and carry paper manifests instead.
- **External tools, the outside platforms or tools the user is forced to use:** To survive daily field friction and maintain route velocity, the veteran delivery driver abandons the Velocity app and cobbles together a shadow workflow using SMS/text messaging, WhatsApp, personal phone screenshots, paper manifests, and direct phone calls.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Pre-Shift Route Capture (Paper & Screenshots): Before leaving the depot, the driver prints or writes out a physical paper manifest (used by five of seven drivers in the focus group) and takes screenshots of their stop list on their personal device so they have a backup when the app crashes on routes exceeding ~40 stops or goes blank in rural dead zones.

Manual Route Navigation & Overrides: Instead of trusting the app's routing engine, the driver relies on local memory and manual overrides to avoid long-term road closures, one-way restrictions, and inaccessible building fronts in favor of rear loading docks.

Doorstep Delivery Logging via SMS/WhatsApp: Standing at a doorstep with a package in one hand—often in bad weather—the driver skips the three-screen "Mark Delivered" flow and buried menus altogether, opting instead to fire off quick text messages or WhatsApp updates to their dispatcher.

Redundant Proof-of-Delivery (POD) Retakes: Because POD photo uploads fail silently ~35% of the time in weak signal areas with no confirmation state or retry queue, the driver either snaps and uploads the same photo up to three times at the doorstep or bypasses in-app upload entirely.

Mid-Route Crash Recovery via Voice Calls: When the Android client hard-crashes mid-route and wipes the remaining stop list from local memory, the driver pulls over, calls the dispatch office, and has a coordinator manually read remaining addresses off a screen.
- **Core frustration, the exact moment the process feels most “broken”:** Severe Time & Velocity Loss: A mid-route crash and recovery phone call burns ~20 minutes of active driving time in a single incident, while triple-retaking POD photos and manually cross-checking paper lists at every stop adds recurring micro-delays across 40+ stops.

Cognitive & Physical Overhead: Juggling a physical paper manifest, personal phone screenshots, a messaging app, and the Velocity client forces one-handed context switching in adverse weather—turning what should be a single-tap interaction into multi-app administrative work.

Zero Automation or Sync: Manual overrides for loading docks and road closures live only in the driver's head rather than updating the system, and off-platform texts require dispatchers to manually reconcile delivery statuses later.
- **The evidence, a specific quote or behavior from the research that proves this:** Your Problem Hook states: "Radical simplification is how we turn a slow, bloated field tool into a fast, single source of truth." Every step of the driver's shadow workflow directly breaks both halves of that promise and drives the renewal crisis identified in the Executive Summary:

Destroys the "Single Source of Truth": Because drivers log deliveries via SMS/WhatsApp and track stops on paper, the platform no longer reflects operational reality. Dispatchers see completed stops stuck "in progress" for 20–60 minutes on their board and abandon the platform to run live operations in WhatsApp groups.

Corrupts the Back-Office Reporting That Wins Deals: Enterprise customers buy Velocity specifically for its powerful administrative reporting. When ~35% of POD photos fail silently and stop completions happen off-platform, the downstream analytics become incomplete and unreliable—eroding the exact value proposition that justified the purchase.

Accelerates Churn to Leaner Competitors: Frontline teams only use ~5% of the app's bloated feature set yet cannot quickly execute that 5%. When veteran drivers prove they can run their routes faster on paper and WhatsApp than inside Velocity, operations leaders lose any justification for renewing—opening the door for leaner routing competitors to replace the platform.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/poornavv-exp/pm-final-project/blob/main/02-discovery/future-state-driver-journey.html
