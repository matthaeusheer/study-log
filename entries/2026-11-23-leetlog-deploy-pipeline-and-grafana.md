---
title: "LeetLog: Deploy Pipeline and Grafana Dashboards"
date: 2026-11-23
tags: [leetlog, ci-cd, grafana, github-actions]
depth: deep          # quick-read | repetition | solid | deep
links:
  - label: "LeetLog"
    url: "https://leetlog.dev"
---

## What I Did
* Set up deploys: Test on every merge to main, Production on release; kept each environment's Stripe events separate
* Built Business and Technical Grafana dashboards fed by a metrics collector, a telemetry table and payment records
* Added an admin "view as persona" switcher
