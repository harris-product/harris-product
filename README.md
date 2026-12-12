# Harris Karim

**Forward deployed product leader · industrial, energy and physical-world AI**

I take AI out of the browser and make it work on real equipment: sensors, controllers, machines with buttons and lights instead of APIs. I've spent ten years shipping enterprise data and AI products, most recently agentic SaaS for sustainability. Here I build the things I want agents to be able to do, then write up what happened when they met the real world.

📍 London · [LinkedIn](https://www.linkedin.com/in/harris-karim/)

---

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
| **JLL** | Senior Director, Global Sustainability AI SaaS Products · Global Product Lead · Product Manager · 2020–2025 |
| **CBRE** | EMEA Product Manager, enterprise property data · 2020 |
| **Lloyds Banking Group** | Product Owner and Product Manager, commercial lending transformation · 2014–2020 |
| **Fitch Ratings** | Business Analyst, financial data transformation · 2011–2014 |

On Deck Climate Tech Fellow (2021) · University of Cambridge Institute for Sustainability Leadership, Sustainable Real Estate · BA (Hons) Economics & Investment, London Metropolitan University

## Toolbox

Python · Model Context Protocol (MCP) · ESP32 / ESPHome · GitHub Actions
Product: discovery, PRDs, roadmaps, enterprise go-to-market, data platforms, customer deployment
