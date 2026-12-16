---
layout: post
title: The buckling method as pseudocode
date: 2027-01-09
description: The track-buckling classifier as a flowchart and pseudocode — the order we published, the order I would use today, and why the difference matters.
tags: railways research machine-learning
categories: research-notes
featured: false
pseudocode: true
mermaid:
  enabled: true
  zoomable: true
related_publications: true
citation: true
---

Paper: Wongkaew, Muanyoksakul, Ngamkhanong, Sresakoolchai, Kaewunruen. _Discover Applied Sciences_ 6, 212 (2024) {% cite DiscovApplSci.6.212 %}. The story is in [predicting how a rail buckles]({{ '/blog/2026/predicting-how-a-rail-buckles/' | relative_url }}).

Prose lets a method sound careful. Pseudocode does not — each step is a line you can disagree with.

## The published order

```mermaid
flowchart LR
    A["FEM track scenarios<br/>(8,000)"] --> B["SMOTE on all cases<br/>(11,079 after)"]
    B --> C["80/20 split"]
    C --> D["k-fold on the 80%<br/>(8,862 cases)"]
    C --> E["Test set<br/>(2,217 cases)"]
    D --> F["Six classifiers"]
    F --> G["Keep XGBoost"]
    G --> H["Reported F1: 0.97"]
    E --> H
```

The five features are ones a track engineer already measures or assumes: lateral stiffness, lateral displacement limit, torsional resistance, unconstrained length, and initial misalignment. The labels — no buckle, snap-through, progressive — come from finite-element runs, not from waiting for a track to fail.

In the paper, SMOTE ran on all 8,000 cases before the 80/20 split. The test set is balanced, 739 cases per mode, so it holds synthetic points too. The 0.97 comes from that order.

## The order I would use today

Hold out the test set first and never oversample it. Oversample inside each training fold only, so the fold being scored never contains a synthetic point either.

```pseudocode
\begin{algorithm}
\caption{Choosing a buckling-mode classifier, as I would run it today}
\begin{algorithmic}
\REQUIRE scenarios $S$ with features $x$ and mode $y \in \{0, 1, 2\}$ (no buckle, snap-through, progressive)
\REQUIRE candidate models $M$: logistic regression, kNN, decision tree, random forest, XGBoost, LightGBM
\PROCEDURE{Choose}{$S, M, k$}
    \STATE hold out a test set $H$ from $S$, stratified by $y$ \COMMENT{never oversampled}
    \STATE split the rest into folds $F_1, \dots, F_k$, stratified by $y$
    \FORALL{$m$ in $M$}
        \FOR{$i = 1$ \TO $k$}
            \STATE $T \gets$ all folds except $F_i$
            \STATE $T \gets$ \CALL{Smote}{$T$} \COMMENT{training folds only}
            \STATE fit $m$ on $T$, then predict the modes in $F_i$
        \ENDFOR
        \STATE record F1 for each mode, and how often snap-through and progressive are confused
    \ENDFOR
    \STATE $m^* \gets$ the model with the best per-mode F1
    \RETURN $m^*$ refitted on the oversampled folds, scored once on $H$
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```

## What I would not do again

**Oversample before the split.** Synthetic points in the test set flatter every model in the bake-off, not only the winner. I would rerun it in the order above and report both numbers side by side.

**Lead with overall F1.** A model that is good at “no buckle” and mixes up the two failure modes is good at the easy part. Snap-through and progressive need different repairs, so the confusion between them is the headline — I said it in the first post and the procedure says it again.

**Train only in the FEM world.** Every fold is simulated track, and misalignment in the training set is a sine wave; real track is welds and tamping. The case study on one Thai alignment is the only step where reality is tested.

The features were the right call. Lateral misalignment, torsional resistance, and the lateral displacement limit came out on top, and an engineer can read that. The case plots are in the [poster]({{ '/assets/pdf/PosterBuckling2.pdf' | relative_url }}) and the [project notes]({{ '/projects/track-buckling/' | relative_url }}); the paper is below.

The habit the paper taught me still holds: pick a label a maintainer already has a word for, then make the ML answer in that word.
