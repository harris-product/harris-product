# Harris Karim

**Forward deployed product leader · B2B SaaS · industrial, energy and physical-world AI**

I build software with customers, not just for them. For ten years I've shipped enterprise B2B data and AI products, most recently agentic SaaS for sustainability at global scale. I'm as comfortable presenting strategy to a C-suite as I am standing on a factory floor working out why the data doesn't match what the operators see, and the best products I've built came from moving between the two.

**This GitHub is where I follow my interest in the physical world**: how software can solve real-life problems when it reaches beyond the screen. I take AI out of the browser and put it to work on real equipment (sensors, controllers, machines with buttons and lights instead of APIs), then write up what happened when it met reality.

📍 London · [LinkedIn](https://www.linkedin.com/in/harris-karim/)

---

## What I do

- **Boardroom to factory floor.** Aligning C-suite on strategy and investment, then working on site with operators, engineers and IT to make it real.
- **Build with customers.** On-site discovery to find where the real problem is, not the one in the RFP, then working prototypes built alongside the customer, on their data, in days rather than quarters.
- **Deploy and harden.** Integrating with legacy systems and messy data, navigating security and stakeholder sign-off, and getting to production.
- **Feed it back into product.** Turning field patterns into roadmap, reusable components and go-to-market that scales beyond one customer.
- **Lead across the table.** Executive workshops, enterprise sales and cross-functional teams across engineering, data and commercial.

## Building

| Project | What it is | Status |
|---|---|---|
| [**air-purifier-mcp**](https://github.com/harris-product/air-purifier-mcp) | An ESP32 inside a Muji air purifier lets Claude press its buttons and read its LEDs, with closed-loop control, quiet-hours guardrails and an audit log | Software shipped · hardware in progress |
| [**industrial-mcp-bridge**](https://github.com/harris-product/industrial-mcp-bridge) | Agents read Modbus equipment freely and change it only with a named human's approval: limits, step limits, interlocks, re-check at approval, audit trail. Includes a pump skid simulator | MVP on simulator |
| [**home-energy-agent**](https://github.com/harris-product/home-energy-agent) | "Run the dishwasher whenever's cheapest before 7am": plans loads against Octopus Agile half-hourly prices and explains the saving | MVP · dry-run scheduling |
| [**edge-predictive-maintenance**](https://github.com/harris-product/edge-predictive-maintenance) | A £10 ESP32 + accelerometer learns a motor's healthy vibration and flags sustained change, with a hint at the cause | MVP on simulated faults |
| [**emissions-ai-evals**](https://github.com/harris-product/emissions-ai-evals) | How good is an AI model at carbon accounting? 84 cases across scope classification, emissions calculation with unit conversion, invoice extraction and meter anomalies, with a baseline scorecard | v0.1 · baseline scored |
| [**forward-deployed-playbook**](https://github.com/harris-product/forward-deployed-playbook) | My templates for customer deployments: discovery, site survey, IT/OT checklist, first 30 days, prototype brief, go-live, postmortem | v0.1 |

## How I build

- **Guardrails live in code, not in the prompt.** If an agent mustn't do something at 2am, it's an interlock, not an instruction.
- **Trust the device, not the model's memory.** Every action is checked against what the equipment actually reports.
- **Everything is reviewable.** Agent actions, refusals and overrides are logged.
- **Product docs ship with the code.** Each repo has a PRD, a decision log and a deployment log of what broke and what changed.
- **Runnable without my hardware.** Simulators come with the code, so anyone can try it.

## Background

| | |
|---|---|
| **IFS** | Senior Product Manager, Sustainability Applications · 2025– |
| **JLL** | Senior Director, Global Sustainability AI SaaS Products · Global Product Lead · Product Manager · 2020–2025 · global B2B SaaS deployed with enterprise clients |
| **CBRE** | EMEA Product Manager, enterprise data across property, sales, tenancy and leases · 2020 |
| **Lloyds Banking Group** | Product Owner and Product Manager, commercial lending transformation · 2014–2020 |
| **Fitch Ratings** | Business Analyst, financial data transformation · 2011–2014 |

On Deck Climate Tech Fellow (2021) · University of Cambridge Institute for Sustainability Leadership, Sustainable Real Estate · BA (Hons) Economics & Investment, London Metropolitan University

## Toolbox

Python · C++ · Model Context Protocol (MCP) · ESP32 / ESPHome · Modbus TCP · MQTT · GitHub Actions
Product: on-site discovery, rapid prototyping, PRDs, roadmaps, enterprise go-to-market, data platforms, customer deployment
