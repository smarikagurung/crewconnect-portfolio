# Product Owner Portfolio | Smarika Gurung

Two independent product case studies with interactive, browser-based prototypes.

| Project | Live demo | Focus |
| --- | --- | --- |
| CrewConnect | [Open CrewConnect](https://smarikagurung.github.io/crewconnect-portfolio/) | Escalation-ready support handoff |
| ParcelLedger | [Open ParcelLedger](https://smarikagurung.github.io/crewconnect-portfolio/parcelledger/) | Intelligent delivery charge resolution |

---

## CrewConnect | Product Owner Case Study

**Smarika Gurung** — Independent product case study exploring an escalation-ready support handoff for enterprise crew travel.

### Overview
CrewConnect illustrates how a booking exception can become a structured support case without requiring a coordinator to repeat booking details. The case study covers discovery, user journeys, MVP scope, prioritised user stories and acceptance criteria, integration requirements, delivery, validation and success measures.

### Try the interactive prototype
Open `index.html` in a browser, or use the GitHub Pages deployment when enabled.

1. Open **Coordinator Workspace** (enterprise customer). Use the sample travel details, search flights and select an itinerary.
2. Choose a simulated booking outcome (provider timeout, traveller validation or fare change), confirm the booking and escalate the exception.
3. Switch to **Support Inbox** (customer support). Select the new case, take ownership, request information or verify an uncertain booking, and provide a customer-facing resolution summary.
4. Return to **My Support Cases** to see the updated status. Use **Reset demo** to restore the initial examples.

### Implementation and scope
- Standalone HTML, CSS and JavaScript; no installation or build required.
- Browser-local sample data; no real bookings, payments, external APIs, authentication or support messages.
- User roles, tenant boundaries and integrations are simulated for demonstration.
- Proposed metrics and workflows are illustrative, not measured production outcomes.

This is an independent concept inspired by public support documentation, not an official C Teleport product or a representation of its internal systems.

---

## ParcelLedger | Product Owner Case Study

ParcelLedger explores how merchants can review unexpected delivery charges and how support teams can resolve routine cases through rule-based automation, assisted decisions and manual investigation. The case study includes MVP scope, eight user stories, acceptance criteria, 20 functional test cases and success metrics.

### Try the interactive prototype

Open [the live ParcelLedger demo](https://smarikagurung.github.io/crewconnect-portfolio/parcelledger/) or open `parcelledger/index.html` locally in a browser.

1. In the **Merchant Workspace**, submit a review for DL-1041 to see an eligible automated credit approval.
2. Submit DL-1043 and open the **Support Workspace** to accept or override the system recommendation.
3. Submit DL-1045 to explore manual review of a higher-value discrepancy.
4. Change the automatic credit threshold through **Automation policy** to see how new requests are routed. Reset the demo for a fresh run.

All delivery records, charge evidence, review decisions and credits are simulated. No live integrations or payment processing. The prototype is standalone HTML, CSS and JavaScript.
