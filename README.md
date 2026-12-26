![NEXORA AI](banner.svg)

**VS Innovations**  
Engineering Intelligent Business Solutions  
Personal portfolio brand of [Valiveti Sivaiah Chowdary](https://github.com/sivavaliveti), Salesforce Developer.  
Independent Personal Portfolio Project

﻿# NEXORA AI public demonstration

A synthetic, login-free product experience with a local-only assistant, responsive layout, light/dark theme, animated technical wallpaper, and reduced-motion support.

The first-visit tutorial guides visitors through the Command Center story and synthetic Service Desk, Integration Hub, Workflow Engine, Org Health, Document Management, Security Center, AI Governance, and assistant examples. Replay is available from the navigation. `Ctrl+K` opens a local command palette.

The Watch Demo popup presents `NEXORA_AI_Demo_English.mp4` as an illustrated project walkthrough. It lazy-loads on open and uses native playback and fullscreen controls.

Live demo: https://sivavaliveti.github.io/nexora-ai-demo/

The Salesforce source release candidate is being prepared separately and remains unpublished pending owner approval.

This repository contains only the static demo, local assets, this README, and the GitHub Pages workflow. The workflow publishes the root page and the reviewed assets. It does not include Salesforce source code, org URLs or data, credentials, or an external AI connection.

## Local preview

Open `index.html` in a modern browser. All sample content is synthetic and the assistant responses are deterministic local examples.

## Hosting

GitHub Pages deploys the root `index.html` through `.github/workflows/pages.yml`. No secrets or paid services are required.

## From intake to review

[Try the lab](https://sivavaliveti.github.io/nexora-ai-demo/#lab) | [Architecture](https://sivavaliveti.github.io/nexora-ai-demo/#architecture) | [Watch the walkthrough](https://sivavaliveti.github.io/nexora-ai-demo/assets/NEXORA_AI_Demo_English.mp4)

Disconnected queues make ownership and failed deliveries hard to follow. Create a fictional ticket, change its status, retry a delivery and review a document. Reset restores the seed data.

```mermaid
flowchart LR
  Operator --> Lab --> Simulation --> BrowserStorage
  Lab --> LocalAnswers
```

The video loads on demand. Canvas animation pauses in hidden tabs. The simulation has no shared backend or live delivery. The VS Innovations release validation passed 39 scoped Apex tests and 29 Jest tests. Browser checks cover selected synthetic flows.

Scoped NEXORA coverage reached 840 of 881 executable Apex lines (95.35%).

[Salesforce source and test evidence](https://github.com/sivavaliveti/nexora-ai-salesforce)

[Public Salesforce Visualforce showcase](https://vsinnovations-dev-ed.develop.my.salesforce-sites.com/nexora)
