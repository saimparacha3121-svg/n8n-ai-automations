# Autonomous n8n & Zapier AI Workflows — Ranked #1 (98/100)

> **Production Agentic Pipelines: Memory Chatbots, HTML Campaign Engines, Anthropic Claude + MCP Toolchains & 15-Node CRM Lead Routing**  
> *Author: **Saim Paracha** · Certified AI Automation Engineer (`SM-2026-E9W4C` · 1st Position Overall) · BS AI @ NUST*

[![n8n](https://img.shields.io/badge/Platform-n8n_AI_Agents_%26_MCP-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)]()
[![Zapier](https://img.shields.io/badge/Multi--App-Zapier_%26_Slack-FF4F00?style=for-the-badge&logo=zapier&logoColor=white)]()
[![Score](https://img.shields.io/badge/Cohort_Rank-1st_Position_(98%2F100)-3DDC97?style=for-the-badge)]()
[![Run Live](https://img.shields.io/badge/Interactive_Studio-Execute_Live_on_Portfolio-FF5B1F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://saimparacha3121-svg.github.io/portfolio/#automations)

---

## Included Workflows

| # | Workflow File / Suite | Core Stack | Outcome & Grade |
| :- | :--- | :--- | :--- |
| **01** | [`01-apex-agency-15-node-lead-engine.json`](./01-apex-agency-15-node-lead-engine.json) | Webhook, HTTP Email Validation, Claude + Pricing Tool, JS Sanitizer, Sheets CRM, Switch, Telegram, Cal.com, Gmail | **15 Nodes · 1st Position** — Qualifies & routes 30–50 daily agency leads in `< 60s` with dedicated error-recovery alerts |
| **02** | [`02-dual-business-chatbot-and-html-email.json`](./02-dual-business-chatbot-and-html-email.json) | Chat Trigger, Google Gemini, Window Memory, n8n Form, Gmail | **98 / 100 · 1st Position** — 6+ turn memory salon booking concierge + raw responsive HTML campaign generator |
| **03** | [`03-claude-mcp-weather-intelligence.json`](./03-claude-mcp-weather-intelligence.json) | Webhook, Anthropic Claude, MCP Client, HTTP Weather & AQI Tool | **HTTP 200 · 1st Position** — Zero-hallucination live Pakistani city weather & AQI health advisories |
| **04** | **Zapier Business Operations Suite** | Google Forms, Formatter, Sheets, Filter, Gmail, Trello, Google Calendar, Slack | **2 Zaps · 6 Apps · 9 Steps** — Budget-gated (`> $999`) lead onboarding & Trello-to-Slack/Calendar kickoff sync |

---

## Architecture — 15-Node Autonomous Lead Engine

```mermaid
flowchart LR
    WH["POST /lead-capture"] --> VAL["HTTP Email Validator"]
    VAL -- "Invalid / Error" --> ERR["Telegram Ops Alert"]
    VAL -- "Deliverable" --> AG["Claude AI Agent + Pricing Tool"]
    AG --> JS["Code: Parse JSON"] --> CRM["Google Sheets CRM"] --> SW{"Switch Tier"}
    SW -- "Hot" --> TG["Telegram VIP + Cal.com Link"]
    SW -- "Warm" --> GM["Gmail Reply -> 24h Wait -> Follow-Up"]
    SW -- "Cold" --> NR["Nurture Drip API"]
```

---

## Interactive Browser Execution
Execute every workflow above step-by-step with live test payloads, chat bubbles, and HTML email rendering on my portfolio:  
**[https://saimparacha3121-svg.github.io/portfolio/#automations](https://saimparacha3121-svg.github.io/portfolio/#automations)**