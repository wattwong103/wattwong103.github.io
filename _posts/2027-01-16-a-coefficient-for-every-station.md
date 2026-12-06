---
layout: distill
title: A coefficient for every station
date: 2027-01-16
description: The equation behind the Blue Line paper, written out once. One regression for the whole line, a regression for each station, and the bandwidth that sits between them.
tags: research urban-planning ridership
categories: research-notes
featured: false

authors:
  - name: Watcharapong Wongkaew
    url: "https://wattwong103.github.io/"
    affiliations:
      name: CSIS, The University of Tokyo

bibliography: 2027-01-16-a-coefficient-for-every-station.bib

toc:
  - name: One coefficient for the whole line
  - name: A coefficient for every station
  - name: The dial between them
  - name: What GWR is not
---

In [land use is not a global coefficient]({{ '/blog/2026/land-use-is-not-a-global-coefficient/' | relative_url }}) I kept saying that a citywide elasticity is a convenient lie. This post writes out the alternative once, so I can stop waving at it. The method is geographically weighted regression (GWR) <d-cite key="brunsdon1996gwr"></d-cite>. The application is our Blue Line paper <d-cite key="wongkaew2026gwr"></d-cite>. No coefficients from that paper appear here. They belong in the paper.

## One coefficient for the whole line

The ordinary model of ridership $$y_i$$ at station $$i$$, with land-use and related variables $$x_{ik}$$:

$$
y_i = \beta_0 + \sum_{k=1}^{p} \beta_k \, x_{ik} + \varepsilon_i
$$

Every station shares $$\beta_k$$. A square metre of office space next to Sukhumvit and next to Tha Phra moves ridership by the same amount, because the equation says so. That is not a finding. It is an assumption you can only see once you write the equation down.

## A coefficient for every station

GWR lets each coefficient depend on where the station is. With $$(u_i, v_i)$$ the location of station $$i$$<d-footnote>Which distance and which kernel our paper used is in its methods section. I am not restating them here, because a blog paraphrase of a methods section is how errors spread.</d-footnote>:

$$
y_i = \beta_0(u_i, v_i) + \sum_{k=1}^{p} \beta_k(u_i, v_i) \, x_{ik} + \varepsilon_i
$$

Each station gets its own weighted least-squares fit. Stations near $$i$$ count a lot, and stations far away count little:

$$
\hat{\boldsymbol\beta}(u_i, v_i) = \left( X^\top W_i X \right)^{-1} X^\top W_i \, \mathbf{y},
\qquad
W_i = \operatorname{diag}(w_{i1}, \dots, w_{in})
$$

The weights come from a kernel of the distance $$d_{ij}$$ between stations $$i$$ and $$j$$. Two common choices <d-cite key="fotheringham2002gwr"></d-cite> are the Gaussian and the bisquare:

$$
w_{ij} = \exp\!\left( -\tfrac{1}{2} \left( \tfrac{d_{ij}}{b} \right)^{2} \right)
\qquad \text{or} \qquad
w_{ij} =
\begin{cases}
\left( 1 - (d_{ij}/b)^2 \right)^2 & d_{ij} < b \\
0 & \text{otherwise}
\end{cases}
$$

The paper also repeats this across time slices of the day, so a coefficient can differ between the morning and the evening, not only between stations. That is the "spatiotemporal" in the title.

## The dial between them

The bandwidth $$b$$ is the whole argument in one number.

- As $$b$$ grows, every weight tends to one, and GWR turns back into the single citywide regression.
- As $$b$$ shrinks, each station is fitted almost alone, and the coefficients start chasing noise.

So the choice is not between "global" and "local". It is where on that dial the data can support you. GWR picks $$b$$ from the data, usually by cross-validation or a corrected AIC <d-cite key="fotheringham2002gwr"></d-cite>, instead of by taste. That is the part I trust most. The method has to earn its locality.

## What GWR is not

It is not a causal design. A local coefficient says land use and ridership move together around this station. It does not say a new mall will add riders there. That needs an opening, an instrument or a panel with a shock: a different paper.

It is also easy to over-read. A map of local coefficients invites you to see geography in every colour change, and some of those changes are noise at the edge of the bandwidth. I would rather argue with a map like that than hide behind one star on a citywide beta. But the map is a description. It is the description Bangkok did not have, and that is enough for one paper.

The [accessibility index]({{ '/blog/2026/accessibility-index-bangkok/' | relative_url }}) asks the complementary question: not how land use loads a station, but whether you can reach the city from it at all.
