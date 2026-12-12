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
| **industrial-mcp-bridge** | Safe agent access to Modbus / OPC UA equipment: read-only by default, writes gated and logged | Next |
| **home-energy-agent** | Shifts real household loads to the cheapest half-hours on a UK dynamic tariff, and explains why | Planned |
| **edge-predictive-maintenance** | Vibration sensing and on-device anomaly detection on an ESP32 | Planned |
| **forward-deployed-playbook** | Site survey, IT/OT integration checklist, first-30-days plan, postmortem templates | Planned |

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

Python · Model Context Protocol (MCP) · ESP32 / ESPHome · GitHub Actions
Product: on-site discovery, rapid prototyping, PRDs, roadmaps, enterprise go-to-market, data platforms, customer deployment
