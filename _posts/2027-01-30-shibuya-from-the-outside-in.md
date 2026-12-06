---
layout: post
title: Shibuya, from the outside in
date: 2027-01-30
description: The station atlas located on a real map. The only measured part is about 60 metres across, and everything else is drawn by hand.
tags: tokyo railways open-source
categories: mobility-innovation
featured: false
map: true
images:
  slider: true
toc:
  sidebar: left
---

[Shibuya has no denominator]({{ '/blog/2026/shibuya-has-no-denominator/' | relative_url }}) was about what the [station atlas]({{ '/projects/14_project/' | relative_url }}) does not know. This post is about what it does know, put on a real map. Spoiler: the measured part is small enough to walk across in a minute.

## The measured part

The best public source is MLIT's PLATEAU model of the underground passages by the west exit. The box below is the union of that model's tile bounds, taken straight from the atlas repository. Drag and zoom the map.

<!-- prettier-ignore-start -->
```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "id": "pilot-west-exit-source-envelope",
        "sourceId": "plateau-uc24-13-shibuya-west",
        "status": "provisional-source-envelope",
        "representedDate": "2024-12",
        "verifiedPublicBoundary": false,
        "note": "Union of tile bounds; not an exit inventory, walking area, or full station boundary"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [139.70063158770867, 35.65712242305577],
            [139.70130496291296, 35.65712242305577],
            [139.70130496291296, 35.65769243044486],
            [139.70063158770867, 35.65769243044486],
            [139.70063158770867, 35.65712242305577]
          ]
        ]
      }
    }
  ]
}
```
<!-- prettier-ignore-end -->

That box is about **61 by 63 metres**. Inside it are 59 tiles, 343 feature IDs, four room IDs and one building. It is source geometry for one small area under one exit, and it still has to be decoded and checked. It is not the station, and not a boundary anyone has verified. Its own metadata says so: `verifiedPublicBoundary: false`.

## The drawn part

Everything else in the atlas is schematic: eight levels from 3F down to B5, eight surrounding building envelopes, and 20 selected exits. Here is how the release looks.

<swiper-container keyboard="true" navigation="true" pagination="true" pagination-clickable="true" pagination-dynamic-bullets="true" rewind="true">
  <swiper-slide>{% include figure.liquid loading="eager" path="assets/img/shibuya/station-and-hikarie.jpg" class="img-fluid rounded z-depth-1" %}</swiper-slide>
  <swiper-slide>{% include figure.liquid loading="eager" path="assets/img/shibuya/floor-plan-b2.jpg" class="img-fluid rounded z-depth-1" %}</swiper-slide>
  <swiper-slide>{% include figure.liquid loading="eager" path="assets/img/shibuya/buildings-mark-city.jpg" class="img-fluid rounded z-depth-1" %}</swiper-slide>
</swiper-container>

<div class="caption">
  Saved at the 1.0.0 release: the station with Hikarie, the B2 floor plan, and the building view around Mark City.
</div>

The pictures look finished, which is the trap. A clean render makes it easy to forget that the shapes were placed by eye. That is why every one of them is labelled schematic, and every exit link carries its source and date.

## Why put a 60-metre box on a blog

Because the size of the measured area is the honest headline. "A 3D model of Shibuya Station" sounds like a survey. "About 60 metres of measured passage, plus a careful drawing of the rest" is what exists. The gap between those two sentences is the work still to do: metric polygons, levels per facility, checkpoints held out of the alignment, dated closures, and someone standing at the exits checking which landings a lift really serves.

Open the atlas at [wattwong103.github.io/transit-layout](https://wattwong103.github.io/transit-layout/). The code and the source register are on [GitHub](https://github.com/wattwong103/transit-layout).
