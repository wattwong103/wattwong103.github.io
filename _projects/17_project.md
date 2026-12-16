---
layout: page
title: Bus GPS alone
img: assets/img/bus-gps.jpg
description: In progress — what a city can learn from bus GPS when it has nothing else, starting with how bus-GPS measurements degrade as pings get sparser
importance: 2
category: "Transport and mobility"
permalink: /projects/bus-gps/
---

Status: **in progress**. The code and the data are private, and there are no results to show yet.

What can a city learn from bus GPS when it has nothing else — no passenger counts, no fare cards, no route IDs, and no schedule? The first case is Bangkok, with a multi-vendor bus GPS feed from January 2023. The working name is BusProject.

### The first study

BUS-001 asks how five operational measurements change when a dense GPS record is thinned: spot speed, straight-line distance, in-service hours, long stops, and the map-matched path. The design was fixed before the analysis — hypotheses, frozen thresholds, and a reference gate that has to pass before any metric is scored. The thinning library and the first speed comparisons are in place. Final estimates are pending.

### What it is not

It is measurement research, not a feed generator. GPS alone does not make a valid GTFS Schedule or Realtime feed, and this is not the first method to infer GTFS from GPS. Whatever the Bangkok curves turn out to be, they are not claimed for other cities, seasons, vendors, or GPS systems.

### Data and release

Every output is aggregate: no vehicle IDs, tracks, or coordinates leave the analysis. The rights audit of the Bangkok feed has not established permission to redistribute or publish it, so the public claim stops at code review and synthetic checks until that is cleared — and Bangkok-derived numbers stay off this site.

Feed quality, route recovery, service reliability, and access are possible follow-on studies. Each needs its own validation data, and none has started.
