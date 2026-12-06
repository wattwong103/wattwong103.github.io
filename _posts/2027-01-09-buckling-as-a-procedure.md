---
layout: post
title: Buckling, as a procedure
date: 2027-01-09
description: The track-buckling classifier written as pseudocode and a flowchart. Written that way, the weak step is easy to spot.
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

[Predicting how a rail buckles]({{ '/blog/2026/predicting-how-a-rail-buckles/' | relative_url }}) told the story of the paper {% cite DiscovApplSci.6.212 %}. This post writes the method down as a procedure. Prose lets a method sound careful. Pseudocode shows each step, and the weak one has nowhere to hide.

## The pipeline

The middle boxes follow the order of the procedure further down.

```mermaid
flowchart LR
    A["FEM track scenarios<br/>(about 8,000)"] --> B["Five track features"]
    A --> C["Label: no buckle,<br/>snap-through, progressive"]
    B --> D["k-fold split"]
    C --> D
    D --> E["SMOTE on the<br/>minority modes"]
    E --> F["Six classifiers"]
    F --> G["Keep XGBoost<br/>(F1 0.97)"]
    G --> H["Feature importance"]
    G --> I["Case study on a<br/>Thai alignment"]
```

The five features are the ones a track engineer already measures or assumes: lateral stiffness, lateral displacement limit, torsional resistance, unconstrained length and initial misalignment. The labels come from finite-element runs, not from waiting for a track to fail.

## The procedure

This is the training loop written the way I would run it today. The oversampling sits inside each training fold, so the fold being scored never contains a synthetic point. If you are checking the published numbers, compare against the paper's methods section, not this page.

```pseudocode
\begin{algorithm}
\caption{Choosing a buckling-mode classifier}
\begin{algorithmic}
\REQUIRE scenarios $S$ with features $x$ and mode $y \in \{0, 1, 2\}$ (no buckle, snap-through, progressive)
\REQUIRE candidate models $M$ = logistic regression, kNN, decision tree, random forest, XGBoost, LightGBM
\PROCEDURE{Choose}{$S, M, k$}
    \STATE split $S$ into folds $F_1, \dots, F_k$, stratified by $y$
    \FORALL{$m$ in $M$}
        \FOR{$i = 1$ \TO $k$}
            \STATE $T \gets$ all folds except $F_i$
            \STATE $T \gets$ \CALL{Smote}{$T$} \COMMENT{minority modes, training folds only}
            \STATE fit $m$ on $T$, then predict the modes in $F_i$
        \ENDFOR
        \STATE record F1 for each mode, and how often snap-through and progressive are confused
    \ENDFOR
    \RETURN the model with the best per-mode F1
\ENDPROCEDURE
\end{algorithmic}
\end{algorithm}
```

## What writing it down shows

Three things jump out once the method is on one screen.

**The return line is not the one we reported.** The paper led with overall F1, 0.97 for XGBoost. The procedure above returns per-mode F1, because a model that is good at "no buckle" and mixes up the two failure modes is good at the easy part. I said this in the first post and I am saying it again: snap-through and progressive need different repairs, so that confusion is the headline number.

**The data never leaves the FEM world until the last box.** Every fold is simulated track. In the training data, misalignment is a sine wave, and real track is welds and tamping. The case study on a Thai alignment is the only step where reality is tested, and it is one alignment.

**The features are a choice we made.** Five inputs, all ones an engineer recognises. That is why feature importance is readable: lateral misalignment, torsional resistance and the lateral displacement limit came out on top. A model fed raw sensor streams might score higher and explain less.

The poster is [here]({{ '/assets/pdf/PosterBuckling2.pdf' | relative_url }}), the project notes are [here]({{ '/projects/7_project/' | relative_url }}), and the paper is below.
