---
layout: post
title: Centimetres on the sleeper
date: 2027-01-02
description: The railway Flood Risk Index drawn as the track it measures — ballast, sleeper, railhead — and what the control room does in each band.
tags: railways research climate
categories: research-notes
featured: false
tikzjax: true
---

The Flood Risk Index reads off the track itself — water in the ballast, at the sleeper, over the railhead. [The floodplain post]({{ '/blog/2026/when-the-railway-is-a-floodplain/' | relative_url }}) gave it as a table. This is the drawing.

<div class="tikz-figure">
<script type="text/tikz">
\begin{tikzpicture}[scale=0.9]
  \fill[white] (-6.6,-0.9) rectangle (7.4,8.4);
  \fill[blue!8] (-5.2,0) rectangle (5.2,3);
  \fill[blue!16] (-5.2,3) rectangle (5.2,6);
  \fill[blue!28] (-5.2,6) rectangle (5.2,7);
  \fill[blue!42] (-5.2,7) rectangle (5.2,8);
  \draw[thick] (-5.2,0) -- (5.2,0);
  \fill[black!30] (-4.2,0) -- (-2.8,3) -- (2.8,3) -- (4.2,0) -- cycle;
  \draw (-4.2,0) -- (-2.8,3) -- (2.8,3) -- (4.2,0);
  \fill[black!55] (-3.2,3) rectangle (3.2,4.1);
  \fill[black!80] (-2.1,4.1) rectangle (-1.6,6);
  \fill[black!80] (1.6,4.1) rectangle (2.1,6);
  \draw[dashed] (-5.2,3) -- (5.2,3);
  \draw[dashed] (-5.2,6) -- (5.2,6);
  \draw[dashed] (-5.2,7) -- (5.2,7);
  \node[right] at (5.3,3) {30 cm};
  \node[right] at (5.3,6) {60 cm};
  \node[right] at (5.3,7) {70 cm};
  \node[right] at (5.3,0) {0};
  \node[left] at (-5.3,1.5) {FRI 1};
  \node[left] at (-5.3,4.5) {FRI 2};
  \node[left] at (-5.3,6.5) {FRI 3};
  \node[left] at (-5.3,7.6) {FRI 4};
  \node at (0,1.4) {ballast};
  \node[white] at (0,3.55) {sleeper};
  \node at (0,5.1) {rail};
  \node at (0,-0.55) {schematic, not to scale};
\end{tikzpicture}
</script>
</div>

Two of the thresholds are parts of the track: the bottom of the sleeper at **30 cm** and the railhead at **60 cm**. The third, **70 cm**, is the margin over the railhead where operations stop. The model's job is to say which band a kilometre of track is in. It is not asked for a flood probability; the control room has a rule for each band, not for 0.37.

## What the control room does in each band

<!-- prettier-ignore-start -->
> ##### FRI 0 and 1: run
>
> No water, or water in the ballast below the bottom of the sleeper (up to 30 cm). Trains run — with caution once there is water.
{: .block-tip }

> ##### FRI 2 and 3: slow, then almost stop
>
> At 31–60 cm the water is between the sleeper and the railhead: reduced speed. At 61–70 cm it is over the railhead: minimal operations.
{: .block-warning }

> ##### FRI 4: close the line
>
> More than 70 cm. No operations.
{: .block-danger }
<!-- prettier-ignore-end -->

That is the whole index: four lines on a drawing of a track, and an action for each band.

## How a kilometre gets its band

Four risk-factor families went in — climate, drainage basin, slope, and elevation — with digital surface models to place the track in the terrain and twelve years of climate records (2005–2016). Most location-years never flood, so we used ADASYN on the flooded cases. Extra Trees was the classifier we kept: **0.71** F1 on the 2015–2016 test years. I lead with that number, not with the 0.98 on training. The [poster]({{ '/assets/pdf/PosterFlood.pdf' | relative_url }}) has the rest.

## The figures

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/flooded-railway.jpg" title="Flooded railway track" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/flood-simulation.png" title="Flood simulation" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/flood-lev.png" title="Flood level analysis" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: a flooded track in the monsoon. Centre: flood simulation. Right: flood level analysis.
</div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/model-perf.png" title="Model comparison" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/feature-imp.png" title="Feature importance" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: the classifiers compared. Right: feature importance, led by the rainfall measures.
</div>

{% include figure.liquid path="assets/img/flood-risk-viz.png" title="Predicted flood risk along the network" class="img-fluid rounded z-depth-1" zoomable=true %}

<div class="caption">
  Predicted risk along the network from north to south: ground in green, rail in brown, water in blue.
</div>

## Depth is all it sees

The index is depth and nothing else. How fast the water moves, how long it stays, and what it does to the ballast once it drains are all outside it. A track that sat at FRI 1 for three days is not the same track afterwards. That is a different question — a geotechnical one. A classifier will not answer it.

The papers are the ICCBEI 2023 and ICRT 2024 orals on [publications]({{ '/publications/' | relative_url }}); the project is [Railway Flood Risk Mapping]({{ '/projects/railway-flood-risk/' | relative_url }}). Same rule as the floodplain post: the index has to be a sentence in the control room.
