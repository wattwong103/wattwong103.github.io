---
layout: post
title: Three bugs that drew fine
date: 2027-02-06
description: From the Shibuya atlas audit. A background in the wrong place, turns that vanished from routes, and lifts drawn at one end. None of them crashed, and all three looked right.
tags: coding tokyo open-source
categories: research-notes
featured: false
code_diff: true
---

The [station atlas]({{ '/projects/14_project/' | relative_url }}) had an audit before its 1.0.0 release. The audit found plenty of data problems, which [Shibuya has no denominator]({{ '/blog/2026/shibuya-has-no-denominator/' | relative_url }}) covers. It also found three rendering bugs. None of them crashed or threw a warning, and every screenshot looked fine. The code is MIT on [GitHub](https://github.com/wattwong103/transit-layout). The diffs below are the real ones, between the audited baseline and the release.

## 1. A background in the wrong place

Each floor plan is an SVG with a `viewBox`, four numbers: the x and y of the top-left corner, then the width and height. The background rectangle that catches clicks kept only the width and height, so it was always drawn at (0, 0).

<!-- prettier-ignore-start -->
```diff2html
diff --git a/src/components/map/FloorMap.tsx b/src/components/map/FloorMap.tsx
index b6419dc..a5ad4ef 100644
--- a/src/components/map/FloorMap.tsx
+++ b/src/components/map/FloorMap.tsx
@@ -33,7 +33,7 @@ export default function FloorMap({
     () => new Map(allNodes.map((n) => [n.id, n])),
     [allNodes]
   );
-  const [, , vw, vh] = floorPlan.svgViewBox.split(" ").map(Number);
+  const [minX, minY, vw, vh] = floorPlan.svgViewBox.split(/[,\s]+/).map(Number);
 
   // Determine vertical slide direction
   const slideDirection =
@@ -56,6 +56,8 @@ export default function FloorMap({
         <MapViewport viewBox={floorPlan.svgViewBox}>
           <MapDefs />
           <rect
+            x={minX}
+            y={minY}
             width={vw}
             height={vh}
             fill="#0d1117"
```
<!-- prettier-ignore-end -->

B5's view box is `1040 20 310 860`. Its background started at x = 0 and ended at x = 310, while the visible area starts at x = 1040. Every one of the eight floors had a non-zero origin, and on four of them the background missed the visible area completely. Clicking empty floor to clear a selection did nothing there, and nothing looked wrong. The fix is two attributes, plus a split that also accepts commas.

## 2. Turns that vanished from routes

Route instructions merge consecutive walkway steps on the same floor, so the text says "walk to the gate" instead of five tiny steps. This was the merge:

<!-- prettier-ignore-start -->
{% highlight typescript linenos %}
function mergeWalkways(steps: RouteStep[]): RouteStep[] {
  const merged: RouteStep[] = [];

  for (const step of steps) {
    const prev = merged[merged.length - 1];

    if (
      prev &&
      prev.edgeType === "walkway" &&
      step.edgeType === "walkway" &&
      !prev.floorChange &&
      !step.floorChange &&
      prev.floor === step.floor
    ) {
      prev.toNode = step.toNode;
      prev.duration += step.duration;
    } else {
      merged.push({ ...step });
    }
  }
{% endhighlight %}
<!-- prettier-ignore-end -->

Line 15 is right for the text and wrong for the map. Both route renderers drew lines between the merged steps' endpoints, so every bend inside a merged stretch disappeared, and a route that turned a corner was drawn as a straight line across it. The fix keeps the full node path next to the instructions and draws the line through it:

<!-- prettier-ignore-start -->
```diff
@@ -45,6 +45,7 @@ export function formatRoute(
 
   return {
     totalTime: path.totalWeight,
+    nodeIds: [...path.nodeIds],
     steps: merged,
   };
 }
```
<!-- prettier-ignore-end -->

Text and drawing want different granularity. The bug came from making one structure serve both.

## 3. Lifts drawn at one end

The 3D overview drew each lift as a column between two floors:

<!-- prettier-ignore-start -->
{% highlight typescript linenos %}
const fromElev = getElevation(from.floor);
const toElev = getElevation(to.floor);
const node = fromElev > toElev ? from : to;

return {
  id: edge.id,
  box: getColumnBox(
    node.position.x,
    node.position.y,
    Math.max(fromElev, toElev),
    Math.min(fromElev, toElev),
    7
  ),
};
{% endhighlight %}
<!-- prettier-ignore-end -->

Line 3 picks the upper landing, and lines 8 and 9 use its position for the whole column. That is only correct if both landings sit at the same x and y. In the data, some did not. One lift edge runs from (400, 344) to (970, 448). The old code drew a tidy vertical shaft at one end and dropped the other. The release projects both endpoints, draws a straight shaft only when they line up, and otherwise shows the connection as recorded, labelled schematic.

## The pattern

All three bugs made the picture neater than the data. A background in the wrong place looked like empty floor. A route with no bends looked like a clean path. A lift with one end looked like a lift. Rendering code is very good at hiding this kind of error, because the output is designed to look tidy. The audit caught them by reading the code and the data against the drawing, not by looking at the drawing.

The release added 11 regression tests and runs them on every deploy.
