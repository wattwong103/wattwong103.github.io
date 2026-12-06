---
layout: post
title: The numbers under the noise field
date: 2027-01-23
description: BKK/FLOW in checkable form — the terrain transect as a notebook, what the satellite record saw, and the connectivity result on a truncated axis, said so.
tags: research bangkok climate open-source
categories: research-notes
featured: false
pretty_table: true
typograms: true
chart:
  vega_lite: true
---

If BKK/FLOW leaves flood depth empty, the reason should be checkable. Here are the numbers behind [the noise-field post]({{ '/blog/2026/a-flood-map-that-is-a-noise-field/' | relative_url }}) — the transect, what JRC saw, and the one city-scale question it could answer. Everything here is in the public [repository](https://github.com/wattwong103/flood-vul-evac); none of it is new analysis. The tables come from a city run that has since been superseded, and they are labelled that way.

## The pipeline, in one picture

```typograms
 P0 sources --> P1 people --> P2 activities
                                   |
                                   v
 P5 aggregates <-- P4 trajectories <-- P3 trips
       |
       v
 F1,F2 flood impact --> E1,E2 evacuation
                              |
                              v
           U1 publish <-- V1 validation
```

Each run writes its outputs as immutable artefacts with a manifest. The API reads only those runs, and the website reads only the API — so a number on the map can be traced back to one run and one step.

## The transect, as a notebook

Thirty-two terrain samples across the Chao Phraya at Khlong San, about 150 m apart. This notebook is the whole argument for leaving flood depth empty.

{::nomarkdown}
{% assign jupyter_path = "assets/jupyter/srtm-transect.ipynb" | relative_url %}
{% capture notebook_exists %}{% file_exists assets/jupyter/srtm-transect.ipynb %}{% endcapture %}
{% if notebook_exists == "true" %}
{% jupyter_notebook jupyter_path %}
{% else %}

<p>The notebook is missing from this build.</p>
{% endif %}
{:/nomarkdown}

## What the satellite record saw

JRC Global Surface Water is observed, not modelled, so the city run used it. These are annual water areas for the whole Bangkok Metropolitan Administration, from the superseded run.

<table data-toggle="table" data-sortable="true" data-classes="table table-hover">
  <thead>
    <tr>
      <th data-field="year" data-sortable="true">Year</th>
      <th data-field="water" data-sortable="true">Water area (km²)</th>
      <th data-field="known" data-sortable="true">Area with known status (km²)</th>
      <th data-field="share" data-sortable="true">Water share of known area</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>2010</td><td>157.8</td><td>1,625.4</td><td>9.71%</td></tr>
    <tr><td>2011</td><td>170.7</td><td>1,638.2</td><td>10.42%</td></tr>
    <tr><td>2012</td><td>143.4</td><td>1,634.7</td><td>8.77%</td></tr>
    <tr><td>2020</td><td>173.7</td><td>1,641.5</td><td>10.58%</td></tr>
  </tbody>
</table>

An earlier version of these shares was wrong. It divided water by classified pixels only and overstated water **about six times**. Most “no observation” pixels lie outside the area where JRC ever detected water, so they count as not water, not as unknown. The water areas never changed. The denominator did.

## Connectivity

The question is narrow: when road edges that touch water close, what share of the residents in water-touched cells can still reach the network? It was run for three closure assumptions in each of four years.

```vega_lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "description": "Reachable share of modelled residents near water, by year and closure assumption (BKK/FLOW historical city run).",
  "width": "container",
  "height": 260,
  "data": {
    "values": [
      {"year": "2010", "closure": "100% of wet edges", "share": 96.4737},
      {"year": "2010", "closure": "50% of wet edges", "share": 97.2481},
      {"year": "2010", "closure": "25% of wet edges", "share": 97.7858},
      {"year": "2011", "closure": "100% of wet edges", "share": 95.8942},
      {"year": "2011", "closure": "50% of wet edges", "share": 96.5484},
      {"year": "2011", "closure": "25% of wet edges", "share": 97.6087},
      {"year": "2012", "closure": "100% of wet edges", "share": 96.7831},
      {"year": "2012", "closure": "50% of wet edges", "share": 97.0658},
      {"year": "2012", "closure": "25% of wet edges", "share": 97.4778},
      {"year": "2020", "closure": "100% of wet edges", "share": 95.5462},
      {"year": "2020", "closure": "50% of wet edges", "share": 96.9035},
      {"year": "2020", "closure": "25% of wet edges", "share": 97.5644}
    ]
  },
  "mark": {"type": "line", "point": true},
  "encoding": {
    "x": {"field": "year", "type": "ordinal", "title": "Year"},
    "y": {"field": "share", "type": "quantitative", "title": "Residents still connected (%)", "scale": {"domain": [95, 98]}},
    "color": {"field": "closure", "type": "nominal", "title": "Closure assumption", "sort": ["100% of wet edges", "50% of wet edges", "25% of wet edges"]},
    "tooltip": [
      {"field": "year", "type": "ordinal"},
      {"field": "closure", "type": "nominal"},
      {"field": "share", "type": "quantitative", "format": ".2f"}
    ]
  }
}
```

The y-axis starts at 95% — read the numbers, not the slope. Everything sits between about **95.5%** and **97.8%**. Two things in it hold. In every year, closing fewer wet edges leaves more residents connected. And the worst year depends on the closure rule: 2020 with every wet edge closed, 2012 with a quarter of them.

These are connectivity percentages, not evacuation success rates. Routing ignores one-way streets, foot access is an assumption, and the 1,034 candidate shelters, schools, and hospitals in the city are tags, not verified capacity.

## What I would want next

A terrain model whose error is smaller than the range it measures, an observed flood event to validate against, and shelter capacity checked with whoever runs the shelters. Until then BKK/FLOW stays a demonstration, and the numbers stay exactly this narrow. An empty cell with a reason beats a map that traces the error.
