# Marketplace Performance Digest Agent
### Built for The Niche × Srikar Pandrangi

A fully interactive demo of an AI-powered daily performance digest for D2C marketplace management — built as a proof of concept for [The Niche](https://www.theniche.in/), India's full-stack marketplace growth agency.

**[→ View Live Demo](https://tb-srikar-pandrangi.github.io/niche-digest)**

---

## What This Is

D2C brand managers at agencies like The Niche spend hours every morning manually checking performance across Amazon, Flipkart, Blinkit, Zepto, and Instamart — pulling GMV numbers, checking ACoS, flagging stockouts, monitoring competitor prices.

This agent automates that entire morning briefing. It runs at 05:00 IST, scrapes platform APIs, detects anomalies via GPT-4o, and delivers a plain-English digest with zero manual effort.

This repository contains an interactive front-end demo showing what the agent's daily output looks like — built around two real brands from The Niche's portfolio: **Moxie Beauty** and **Gush Beauty**.

---

## Features

**AI Narrative Brief**
A 3-sentence plain-English summary generated each morning — brand-specific, platform-specific, and day-of-week aware. Monday briefs flag structurally weak GMV days. Sunday briefs surface Q-commerce peak demand signals.

**Platform-Specific Metrics**
Each platform surfaces the metrics that actually matter on that platform:
- Amazon → ACoS + Organic Rank + CVR
- Flipkart → ROAS + Visibility Score + Return Rate
- Blinkit / Zepto / Instamart → Dark Store Fill Rate + OOS SKUs + Slot Availability

**Cross-Platform Anomaly Detection**
The agent joins data across platforms to surface insights no single-platform view can catch. Example: *SPF Moisturiser is OOS on Zepto but still running paid ads — pause and redirect ₹2,200/day budget to Amazon until restock.*

**Competitor Price Signals**
Tracks price movements from competing brands in the same category over the last 24 hours, with a plain-English impact statement on what each movement means for the managed brand.

**Day-of-Week Intelligence**
Contextual banner that adjusts expectations based on the day — Monday flags structurally weak GMV, Thursday prompts dark store replenishment before the weekend ramp, Sunday surfaces Q-commerce peak patterns.

**Live Edit Panel**
An in-browser data editor (click `✎ EDIT DATA`) with six tabs — KPIs, Chart, SKUs, Narrative, Anomalies, Competitors — so the team can update numbers without touching code. Changes apply live as you type.

---

## Agent Architecture (Production)

```
05:00 IST — Scheduled trigger (n8n)
     │
     ├── Amazon Seller Central API → GMV, ACoS, Organic Rank, CVR
     ├── Flipkart Seller Hub API   → GMV, ROAS, Visibility Score
     ├── Blinkit Supplier Portal   → Fill Rate, OOS SKUs, Slot Availability
     ├── Zepto Hyperpure Portal    → Fill Rate, OOS Rate
     └── Instamart Seller Portal   → Listing Status, Fill Rate
     │
     ├── Cross-platform anomaly detection
     │     └── GPT-4o prompt with structured metric payload
     │           → Plain-English insights + recommended actions
     │
     ├── Competitor price scraper
     │     └── ASIN-level price monitoring for competitor SKUs
     │
     └── Output → Dashboard refresh + WhatsApp alert for critical flags
```

**Data flow:** Platform CSVs / APIs → Google Sheets (central store) → n8n workflow reads and rewrites dashboard data object → Dashboard auto-refreshes each morning.

**Tools used in production:** n8n, OpenAI GPT-4o, Amazon SP-API, Google Sheets API, WhatsApp Business API.

---

## Demo Instructions

1. Open the [live demo](https://tb-srikar-pandrangi.github.io/niche-digest)
2. Switch between **Moxie Beauty** and **Gush Beauty** using the brand tabs
3. Switch between platforms (Amazon, Flipkart, Blinkit, Zepto, Instamart) — metrics change per platform
4. Click **✎ EDIT DATA** to open the data editor and update any number live
5. Click **REFRESH** to simulate a fresh data pull

---

## Built By

**Srikar Pandrangi** — PGP Startup Leadership, Mesa School of Business

Background in D2C brand strategy and GTM (Untitled Creatives), consulting (Capgemini), and AI automation (n8n agents). This demo was built as part of an application to The Niche's Marketing Lead Generalist role.

[LinkedIn](https://www.linkedin.com/in/srikar-pandrangi) · [Portfolio](https://github.com/tb-srikar-pandrangi)

---

*This is a front-end demo with mock data modelled on publicly available information about The Niche's client portfolio. No proprietary data was used.*
