# VanigamIQ — Procurement Autopilot

AI agents run the routine procurement cycle — RFQs, vendor email, negotiation, comparison, PO dispatch, expediting and reporting — while buyers approve awards and handle exceptions.

**Website:** https://vanigamiq.com | **Company site:** https://innosynth.org | **Contact:** vanigamiq@gmail.com

## What it does

VanigamIQ is built for procurement-heavy organisations running ERP-driven buying (Infor LN, SAP S/4HANA and similar), including Indian engineering and manufacturing. An autopilot of named AI agents handles the day-to-day:

- **Sourcing** — intake, RFQ packaging, spec reading, vendor finding, RFQ writing and quote reading
- **Evaluation & negotiation** — bid evaluation and autonomous negotiation inside a numeric mandate (target, walk-away, max rounds, allowed levers); every message is logged and "subject to internal approval and PO"
- **Purchase orders** — PO writing and dispatch, delivery expediting with a T-14/7/3/0/daily commitment (EDD) trail
- **Reporting** — hierarchy-aware reporting and a control tower: delay-risk model, anomaly detectors (split PO, duplicate demand, limit breach), morning briefs and digests

## How it works

- **Autopilot with 19 named AI agents** doing intake, RFQ packaging, spec reading, vendor finding, RFQ writing, mail, quote reading, bid evaluation, negotiation, PO writing/dispatch, expediting, delay-risk watch, reporting, scorecards, quality liaison, policy checking and data mapping.
- **ERP integration with UI-only mapping (Mapping Studio)** — MS SQL, SAP OData v2/v4, SAP HANA/PostgreSQL/MySQL/Oracle, REST, CSV/Excel; transforms, value maps, DQ checks, maker-checker activation; write-back for POs, ASNs, EDDs to FKMS.
- **Auditable sourcing** — three-quote rule, sealed bids (mandatory above 25 lakh INR, dual opening), waiver register, hash-chained tamper-evident audit log.
- **Dual-channel vendor communication** — portal plus email (SMTP/IMAP) threaded together, in English/Hindi/Tamil, with single-use one-click links for acknowledgement and status (no vendor login needed).
- **Vendor performance** — scorecards (on-time delivery, first-time right, NCR, responsiveness, compliance), A–D grades, engagement tiers, plus AI discovery of new vendors near a delivery location with redacted outbound queries.
- **Fiscal-time native reporting** — quarter/FY/multi-FY views with ratios re-derived (not averaged), org-graph scoping and per-line control.

## Designed for control

- **Mandatory human checkpoints** — award, waiver, above-budget, sealed-bid opening and vendor-master/bank changes can never be automated (locked in the autonomy matrix).
- **Deterministic numbers, generative words** — every score, landed cost, saving and KPI is computed by code; LLM text quoting numbers is checked against it; prompt-injection containment (agents that read vendor content can't send or approve).
- **Configuration over code** — mappings, approval limits, scorecard weights, cadences, templates, retention, autonomy and languages are all set in the UI, versioned, with maker-checker changes.
- **Per-line Pause Autopilot, per-thread Take over**, and an autonomy matrix (Off → Suggest → Draft → Act & notify → Act silently) per action, category and value band.

## Status

This repository documents the VanigamIQ procurement autopilot. The platform is designed and configurable; the demo ERP, people and vendors shown in our materials are fictional (`.example` domain, `+91 00` phones). No production deployment metrics or named customers are claimed — the solution plan is a proposal for review.

## Products of the same team

- **VanigamIQ** — AI agents for the routine procurement cycle (this project) — https://vanigamiq.com
- **InnoSynth EDA Studio** — AI agents driving real Cadence tools (Allegro, OrCAD Capture, Sigrity) for electronics design — https://innosynth.org
- **Forjinn** — self-hosted, fully offline orchestration for enterprise AI agents (LangChain, LangGraph, CrewAI, AutoGen, Google ADK) — https://forjinn.com
