---
title: ProbSevere Project
date: 2026-12-21 12:00:00 -500
categories: [Projects]
tags: [Latest Post]
---

# From Weather Data to a Live Risk Console: Building a ProbSevere Emergency-Risk Pipeline with LM Studio Bionic

**What I built:** A complete, self-hosting severe-weather risk system that turns NOAA's ProbSevere 2-minute storm forecasts into dollar-valued economic risk maps for every census tract in the country — updated in near real-time, queryable through a REST API, and displayed on an interactive web console.

![ProbSevere risk console — live census-tract risk map with top-15 threat HUD](console-screenshot.png)

*The ProbSevere risk console: live severe-weather risk rendered on an interactive census-tract map, with the top-15 highest-threat tracts heads-up display.*

## The pipeline, end to end

- **Live analysis** — A Python analyzer fetches NOAA's latest ProbSevere snapshot every 2 minutes, intersects storm cells with FEMA National Risk Index census-tract exposure, and computes probabilistic economic loss (tor/hail/wind), relative risk scores, and EAL ratios per tract. It runs in both live and archive modes, so past events can be replayed on demand.
- **Calibration** — A dedicated script validates the forecast probabilities against *observed* storm reports, fitting calibration curves so the numbers mean what they claim to mean.
- **Storage & API** — Outputs are ingested into SQLite with time-indexed snapshots; a FastAPI backend serves real-time, historical, and 1-hour composite queries, proxying map tiles and radar reflectivity so the console works even on locked-down networks.
- **Web console** — A JavaScript/MapLibre/deck.gl map with SPC-style color coding, click-a-tract detail panels, a top-15 threat HUD with fly-to zoom, snapshot looping, and changeable basemaps.
- **Operations** — A watchdog, orchestrator, and one-command startup make it run unattended at logon; a central `config.py` makes the entire project relocatable to any drive or machine with zero code edits.

## Why LM Studio Bionic?

This project was built entirely through agentic collaboration — dozens of sessions where the AI wrote the code, ran it, debugged the failures, and even handed off context to successor agents when sessions ran long. It didn't just autocomplete; it *operated*: running the pipeline end-to-end, diagnosing a slow USB drive and orchestrating a 30 GB migration to NVMe (cutting ingest time from 78 seconds to 2.4), centralizing hardcoded paths into a single config, and pushing every change to GitHub. The result is production-grade software maintained by a human director and an AI engineer — a glimpse of how much faster one person can move with the right harness.

**Everything is open source:** [github.com/haboober/Bionic-ProbSevere](https://github.com/haboober/Bionic-ProbSevere)
