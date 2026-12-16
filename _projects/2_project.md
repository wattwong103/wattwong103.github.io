---
layout: page
title: Bangkok Fares
description: What it really costs to get around Bangkok — a door-to-door trip planner with the fare for every leg, a reach map, and a mode comparison (formerly NaviCity)
img: assets/img/bangkok-fares.jpg
importance: 4
category: "Transport and mobility"
github: https://github.com/wattwong103/transport-cost
permalink: /projects/bangkok-fares/
---

Open it: [wattwong103.github.io/transport-cost](https://wattwong103.github.io/transport-cost/). Code: [github.com/wattwong103/transport-cost](https://github.com/wattwong103/transport-cost).

This started as NaviCity, a trial with two separate modules — taxi and ride-hail, bus and rail. It is now one site, Bangkok Fares: what a trip really costs, leg by leg, on every mode you could take. Everything runs in the browser; there is no server.

{% include figure.liquid loading="eager" path="assets/img/bangkok-fares.jpg" title="Bangkok Fares trip planner" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Siam to Mo Chit: the BTS is fastest at 43 THB, a bus is cheapest at 15 THB, and the planner shows both.
</div>

### Three pages

- **Trip planner.** Door-to-door routes by rail, BMTA bus, boat, and walking, with the fare for every leg — plus the same trip by taxi, Grab, motorcycle taxi, and tuk-tuk. Every trip has a shareable URL.
- **Reach map.** The fare or the travel time to every part of the city from any starting point, by public transport or by road.
- **Compare modes.** What a trip of a given length costs on each mode, with every fare table and its source.

### How it routes

Each bus route, boat service, and rail line keeps its identity in the graph, so a fare leg starts every time you board and is recomputed from that mode's own table as you ride. Three profiles — cheapest, recommended, fastest — weigh fare against minutes and walking. Platform changes inside one fare system are free, and the MRT Blue–Purple entry-fee discount is applied afterwards.

### Data

- Bus and boat routes, stops, and headways come from the national GTFS feed published by the Office of Transport and Traffic Policy and Planning (OTP), Ministry of Transport, under CC BY 4.0. It replaced the 2018 BMTA feed the site used before.
- Rail stations and lines come from OpenStreetMap (ODbL).
- Fares come from operator announcements and news reports, each with its source and date. They were last checked on **6 December 2026**. A fare that could not be confirmed from a 2025–2026 source is marked as an estimate, and the site shows it that way.

### What it does not model

The 40 THB daily cap on the Red and Purple lines, concession fares, and the 45 THB common fare for Thai nationals from 1 January 2027 are not applied per trip. A fare planner that quietly skips a cap is wrong for exactly the riders who use it most, so the gap is listed here rather than hidden.
