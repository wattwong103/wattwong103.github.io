---
layout: page
title: trajectory-viz
img: assets/img/trajectory-viz.jpg
description: In progress — a map dashboard for agent-based mobility output. FastAPI and DuckDB backend, React, deck.gl, and MapLibre frontend
importance: 3
category: "Current research at UTokyo"
permalink: /projects/trajectory-viz/
---

Status: **in progress**. The repository is private while I work on it, so this page describes what the tool does, not a release you can download.

trajectory-viz is the dashboard I am building to look at [Pseudo-PFLOW]({{ '/projects/pseudo-pflow/' | relative_url }}) output — on the order of 4.5 million truck and taxi trips a day, too many to read as CSV or plot in a notebook. It started as a two-source viewer for those runs and is turning into a general tool for any trajectory data that can be written as trips and waypoints.

### How it works

- **Declarative sources.** A block in `sources.yaml` adds a dataset without any backend code changes. A new ABM shows up in the interface as a new vehicle-type button.
- **Five input formats.** GPX tracks, GeoJSON lines and points, NDJSON pings, Parquet extracts, and ABM trip CSVs, plus static POI layers. Sources with only timestamped points get trips built at ingest, split by time gap, by day, or kept as a single trip.
- **Storage and API.** Trips and waypoints go into DuckDB, indexed on the columns used for filtering, with FastAPI on top.
- **Map.** React, deck.gl, and MapLibre: trails, OD arcs, heatmaps, link density, clusters, speed gradients, dwell markers, POIs, zones, and A/B grid differences.

### What you can ask it

- Trip filters: hour, distance, average speed, dwell time, and route detour ratio.
- Trip-chain queries: chain length, round trips, multi-stop chains, and trips that pass through a chosen box.
- Per-segment speed and dwell for one trajectory, and clustering by route similarity (Jaccard overlap of link sets).
- Shareable views: every filter is kept in the URL hash.

The work in progress adds transport mode as a filter and colour, a pedestrian footfall layer, real PLATEAU building footprints, and a “pedestrianise this zone” scenario that removes car trips entering a box and reports the change in trips and vehicle-kilometres. These came out of a pedestrian-superblock analysis around Kichijōji.

### One rule worth repeating

Taxi `vehicle_id`s restart from 1 in every city, so Tokyo taxi #47 and Osaka taxi #47 are different vehicles. The database stores a globally unique `vehicle_key` (`taxi:tokyo:47`), and every grouping and distinct count uses it. Bugs like this do not crash. They silently merge two fleets into one.

Blog: [A map you can question]({{ '/blog/2026/a-map-you-can-question/' | relative_url }}).
