---
layout: post
title: Sixty metres of Shibuya
date: 2027-01-30
description: The station atlas on a real map. The only part with a public source behind it is about 60 metres across — everything else is drawn.
tags: tokyo railways open-source
categories: mobility-innovation
featured: false
map: true
images:
  slider: true
toc:
  sidebar: left
---

The part of the [station atlas]({{ '/projects/shibuya-station-atlas/' | relative_url }}) with a public source behind it is about 60 metres across. Everything else is drawn.

## The sourced part

The best public source is MLIT’s PLATEAU model of the underground passages by the west exit. The box below is the union of that model’s tile bounds, taken from the atlas repository.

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

About **61 by 63 metres**: 59 tiles, 343 feature IDs, four room IDs, one building. It is a source envelope for one small area under one exit, and the geometry inside it still has to be decoded and checked. It is not the station, and it is not a boundary anyone has verified — its own metadata says `verifiedPublicBoundary: false`.

## The drawn part

Everything else in the atlas is schematic: eight levels from 3F down to B5, eight surrounding building envelopes, and 20 selected exits.

<swiper-container keyboard="true" navigation="true" pagination="true" pagination-clickable="true" pagination-dynamic-bullets="true" rewind="true">
  <swiper-slide>{% include figure.liquid loading="eager" path="assets/img/shibuya/station-and-hikarie.jpg" class="img-fluid rounded z-depth-1" %}</swiper-slide>
  <swiper-slide>{% include figure.liquid loading="eager" path="assets/img/shibuya/floor-plan-b2.jpg" class="img-fluid rounded z-depth-1" %}</swiper-slide>
  <swiper-slide>{% include figure.liquid loading="eager" path="assets/img/shibuya/buildings-mark-city.jpg" class="img-fluid rounded z-depth-1" %}</swiper-slide>
</swiper-container>

<div class="caption">
  Saved at the 1.0.0 release: the station with Hikarie, the B2 floor plan, and the building view around Mark City.
</div>

The pictures look finished, which is the trap. A clean render makes it easy to forget that every shape was authored on a drawing, not surveyed. That is why each one is labelled schematic, and each exit link carries its source and date.

## The box is the headline

“A 3D model of Shibuya Station” sounds like a survey. “About 60 metres with a public source behind it, and a drawing of the rest” is what exists. The gap between those two sentences is the work listed in [Shibuya has no denominator]({{ '/blog/2026/shibuya-has-no-denominator/' | relative_url }}) — metric polygons, levels per facility, checkpoints held out of the alignment, dated closures, and fieldwork at the exits.

The atlas is at [wattwong103.github.io/transit-layout](https://wattwong103.github.io/transit-layout/); the code and the source register are on [GitHub](https://github.com/wattwong103/transit-layout). Until that gap is closed, it shows the station’s shape. It does not route you through it.
