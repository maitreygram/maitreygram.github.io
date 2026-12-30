---
title: "Comparative Evaluation of 3D Reconstruction Methods for Immersive Visualization of Laboratory Objects"
collection: publications
kind: publication
order: 2
permalink: /publications/lab-object-holograms
authors: Brian De La Cruz<sup>*</sup>, Aaron Y. Zhao<sup>*</sup>, <b>Maitrey Gramopadhye</b>, Sawyer J. Lazar, Xianming Tan, Daniel Szafir, David S. Lawrence
excerpt: 'In this paper, we compare four 3D reconstruction methods (photogrammetry, a NeRF-based method, Gaussian splatting and LiDAR) for creating realistic holograms of laboratory objects for education.'
date: 2026-08-27
venue: 'arXiv preprint'
paperurl: 'https://arxiv.org/abs/2608.27301'
venue_short: 'arXiv preprint, 2026'
teaser: '/images/papers/lab_objects_overview.jpg'
teaser_alt: 'A test tube rack and its hologram, with the four reconstruction methods compared'
result: '17 graduate students rated holograms of 12 lab objects. The NeRF-based method averaged 4 or higher out of 5 on 8 objects, against 5 objects for each of the other three methods.'
---

<div class="card">
  <img src="/images/papers/lab_objects_overview.jpg" alt="A test tube rack and its hologram, with the four reconstruction methods compared: photogrammetry, Gaussian splatting, LiDAR and neural radiance fields"/>
</div>

[View the paper here](https://arxiv.org/abs/2608.27301)

In this study, we examined whether current 3D reconstruction methods can support the creation of realistic holographic representations of laboratory objects for educational use. In this regard, we compared four approaches: photogrammetry, a neural radiance field (NeRF)-based method, Gaussian splatting, and LiDAR. These methods were used to generate holographic models of common laboratory items and their fidelity was evaluated by graduate students. Participants assessed the models for shape, color, texture, and visual defects using a repeated-measures design. Across objects, the NeRF-based method produced the most consistently high-fidelity representations, particularly for transparent, reflective, or low-texture items that were difficult to capture with other approaches. Shape and color were generally reproduced more successfully than texture, suggesting that some visual properties remain more challenging to represent accurately in educational holograms. Beyond identifying the strengths and limitations of each reconstruction method, the study demonstrates a practical workflow for creating immersive learning objects that may support pre-laboratory preparation, spatial reasoning, and student engagement in AR/MR-based educational environments. These findings offer design-relevant insights for educators and researchers developing immersive digital learning experiences.

<div class="row">
  <div class="column">
    <div class="card">
      <img loading="lazy" src="/images/papers/lab_objects_scanned.jpg" alt="Photos of the 12 laboratory objects with their average scores"/>
    </div>
    <div class="card">
      <p>The 12 objects we scanned, with scores averaged over all methods and traits (1 = worst, 5 = best)</p>
    </div>
  </div>
  <div class="column">
    <div class="card">
      <img loading="lazy" src="/images/papers/lab_objects_holograms.jpg" alt="Six holograms of laboratory objects, labelled a to f"/>
    </div>
    <div class="card">
      <p>Example holograms: wash bottle (a, NeRF), filter flask (b, photogrammetry; c, NeRF), heating mantle (d, NeRF) and amber bottle (e, Gaussian splatting; f, NeRF)</p>
    </div>
  </div>
</div>

Cite this paper as:
<pre>
  <code>
    @misc{delacruz2026comparative,
    title = {Comparative Evaluation of 3D Reconstruction Methods for Immersive Visualization of Laboratory Objects},
    author = {Brian De La Cruz and Aaron Y. Zhao and Maitrey Gramopadhye and Sawyer J. Lazar and Xianming Tan and Daniel Szafir and David S. Lawrence},
    year = {2026},
    eprint = {2608.27301},
    archivePrefix = {arXiv},
    primaryClass = {cs.GR}
    }
  </code>
</pre>
