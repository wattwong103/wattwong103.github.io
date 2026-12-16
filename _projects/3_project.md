---
layout: page
title: Travel Time Analysis Methods
description: Comparing Snapshot and Vehicle Trajectory approaches for travel time calculation
img: assets/img/traffic-flow.jpg
importance: 6
category: "Transport and mobility"
permalink: /projects/travel-time-analysis/
---

Travel time on a highway can be measured in more than one way, and the methods disagree most when traffic is worst. This project compared the **Snapshot** method with the **Vehicle Trajectory** method, and within trajectories, travel time indexed by **departure** (DTT) or by **arrival** (ATT).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/tt-comparison.png" title="Comparison of Snapshot and Vehicle Trajectory methods" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/dtt-att-comparison.png" title="Comparison of DTT and ATT" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left: Snapshot and Vehicle Trajectory methods. Right: departure-based (DTT) and arrival-based (ATT) travel time.
</div>

### The methods

- **Snapshot** combines the travel times of all road segments at the same moment, in fixed time intervals. It is simple to run and gives steady numbers, but reacts slowly to sudden congestion.
- **Vehicle Trajectory** follows vehicles between sensor pairs and takes the difference between origin and destination timestamps. It is closer to what drivers experience, but costs more and varies more.
- **DTT** is indexed by the time a vehicle leaves, so it suits trip planning. **ATT** is indexed by the time it arrives, so it is only known after the trip and suits real-time and after-the-fact analysis.

### What a year of sensor data showed

The main case was about 20 km of highway in 4 continuous segments, with a full year of anonymised sensor-pair data. Two more highways were analysed with 3 segments each.

| Method                 | Relative standard deviation | Character                                   |
| ---------------------- | --------------------------- | ------------------------------------------- |
| Snapshot               | Lowest                      | Most consistent measurements                |
| DTT Vehicle Trajectory | Medium                      | Good for prediction                         |
| ATT Vehicle Trajectory | Highest                     | Most sensitive to actual traffic conditions |

- Mean travel times from the three methods were within 1% of each other.
- In free flow they stayed within 1 to 2%. In congestion, Snapshot and DTT ran 3 to 5% above ATT, because they still count vehicles stuck in traffic.
- Evening peaks were 80 to 100% above the early-morning baseline.

### Which to use

1. For traveller information and trip planning, DTT.
2. For evaluating performance after the fact, ATT.
3. For long-term patterns, Snapshot, for its stability.
4. A hybrid of the three gives the fullest picture.

### References

- Taghipour, H., Parsa, A., & Mohammadian, A. K. (2020). Comparative analysis of travel time prediction methods.
- Moonam, H. M. (2016). Analysis of travel time reliability using trajectory data.
- Moonam, H. M., Qin, X., & Zhang, J. (2019). Utilizing data mining techniques to predict expected freeway travel time.
- Wilby, M. R., et al. (2020). Travel time prediction models and comparative analysis.
