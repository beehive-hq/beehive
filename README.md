<div align="center">

<img src="media/logo.svg" width="80" alt="BeeHive logo">

# BeeHive

**Open, API-first and AI-first security incident response platform for SOC and CERT teams.**<br>
Alerts, cases, tasks, observables and conversations in one place, shaped to your team,<br>
driven from the web console, the API, your automations or your AI agents, with one audit trail.

![Status](https://img.shields.io/badge/status-active%20development-0078d4)
![Source](https://img.shields.io/badge/source-open%20at%201.0.0-555)
![Licence](https://img.shields.io/badge/licence-Apache%202.0-555)
![Python](https://img.shields.io/badge/python-3.12-3776ab?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-strict-3178c6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgresql-16-4169e1?logo=postgresql&logoColor=white)

[Highlights](#highlights) · [Features](#features) · [Built for agents](#built-for-agents-and-automation) · [Architecture](#architecture) · [Status](#status)

<br>

<img src="media/tour.webp" alt="A tour of the BeeHive console: a BQL filter on the alert queue, an alert preview, the timeline of a case and the SOC overview dashboard" width="100%">

</div>

## Highlights

<table>
<tr>
<td width="50%" valign="top">
<img src="media/alert-preview.png" alt="Alert queue with the preview of an alert">
<b>Triage the alert queue</b><br>
Every source in one queue, filtered with BQL, an alert previewed without leaving the list, promoted to a case or merged into an existing one.
</td>
<td width="50%" valign="top">
<img src="media/case-details.png" alt="Details of a case">
<b>Investigate in a case</b><br>
Tasks, observables, attachments, custom fields, MITRE ATT&CK techniques and the KPIs of the case, on one page.
</td>
</tr>
<tr>
<td valign="top">
<img src="media/case-timeline.png" alt="Timeline of a case">
<b>Everything is traced</b><br>
Who did what and when, through which door (web console, API, automation or AI agent), with the before and after of each change.
</td>
<td valign="top">
<img src="media/dashboard-soc.png" alt="SOC overview dashboard">
<b>Dashboards and KPIs</b><br>
Time to detect, triage, acknowledge, investigate and resolve on every alert and case, SLA per severity, dashboards built from the same BQL queries.
</td>
</tr>
<tr>
<td valign="top">
<img src="media/search.png" alt="Unified search with the BQL reference">
<b>One query language</b><br>
BQL searches every object in full text, filters, groups and aggregates; the same query drives lists, views, dashboards and the API.
</td>
<td valign="top">
<img src="media/assistant.png" alt="The AI assistant of the web console proposing a change on a case, with Accept and Refuse">
<b>An AI assistant in the console</b><br>
Ask about the page you are on or ask for something to be done: it reads freely, and every change waits for your Accept or Refuse.
</td>
</tr>
</table>

## Features

<div align="center">

**Coming soon.** The full list of what an analyst gets (alerts, cases, observables, conversations, KPIs and SLA, search, modularity, traceability, several organisations) is being written up, and will be presented here.

</div>

## Built for agents and automation

Everything the console does is a documented API call, open to automations and AI agents. Each of them gets only the rights you grant it, set finely for each of its keys, and everything it does is audited under that key's identity:

- **MCP server** at `/mcp`: 81 typed tools covering the analyst's work (search, triage, cases, tasks, observables, conversation).
- **Capabilities document** at `/api/v1/meta`: the vocabularies, fields, statuses and commands of the organisation, readable by an AI agent or a script.
- **Playground commands**: an analyst or an agent runs a command from a case; BeeHive calls your workflow (n8n, Windmill, a script…) or your agent and posts the result back in the conversation.
- **Outbound webhooks**: every change can notify your workflows, signed, so they react without polling.
- **Console assistant**: an AI assistant in the web console that reads freely and asks before every write, through an Accept or Refuse card.

AI agents themselves run outside BeeHive, in [BeeHive Agents](https://github.com/beehive-hq/beehive-agents). Reports are built by [BeeHive Reports](https://github.com/beehive-hq/beehive-reports).

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/architecture-dark.png">
  <img alt="Analysts, automations and AI agents reach BeeHive (API, web console, MCP server), which keeps everything in PostgreSQL 16; the worker takes the jobs from PostgreSQL and calls your agents and workflows: BeeHive Agents, any SOAR, workflow or script" src="media/architecture-light.png" width="100%">
</picture>

- **Backend**: Python 3.12, FastAPI, SQLAlchemy (async), Alembic. A modular monolith, one folder per feature; every change records an audit entry that feeds the timeline, realtime updates and webhooks.
- **Console**: React 18, strict TypeScript, Vite, TanStack Query, Tailwind; the API client is generated from the OpenAPI contract. Dark theme by default, light variant, phone layout.
- **One source of truth**: PostgreSQL holds the data, the search indexes, the job queue and the realtime bus. No second datastore to keep in sync, daily dumps and full-instance archives built in.
- **Security**: Argon2id passwords, hashed API keys and callback tokens, bound parameters everywhere (BQL compiler included), organisation checked on every access, a rate limit on every door.

## Status

BeeHive is in active development. The source code opens here with version **1.0.0**, under the Apache 2.0 licence. Star or watch this repository to be notified.

<div align="center">
<sub>Part of <a href="https://github.com/beehive-hq">BeeHive</a>: <a href="https://github.com/beehive-hq/beehive">BeeHive</a> · <a href="https://github.com/beehive-hq/beehive-agents">BeeHive Agents</a> · <a href="https://github.com/beehive-hq/beehive-reports">BeeHive Reports</a></sub>
</div>
