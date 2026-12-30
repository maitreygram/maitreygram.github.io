---
title: "Generating Executable Action Plans with Environmentally-Aware Language Models"
collection: publications
kind: publication
order: 5
permalink: /publications/Scene-aware-language-planner
authors: <b>Maitrey Gramopadhye</b>, Daniel Szafir
excerpt: 'In this paper, we propose an approach to utilize large language models and convert high level tasks to environmentally-aware action plans that can be directly mapped to executable agent actions. Our approach involves integrating environmental objects and object relations as additional inputs into LLM action plan generation to provide the system with an awareness of its surroundings.'
date: 2023-05-02
venue: 'IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)'
paperurl: 'https://arxiv.org/abs/2210.04964'
codeurl: 'https://github.com/hri-ironlab/scene_aware_language_planner'
venue_short: 'IROS 2023'
teaser: 'https://user-images.githubusercontent.com/24911348/195924327-b4230fe0-e6ec-4cfe-acf5-3ebf3db022a9.png'
teaser_alt: 'Diagram of the planning system'
result: 'Raised plan executability from 16.4% to 50.8%, and correctness from 33.3% to 49.0%, over the baseline in the VirtualHome simulator.'
---

<div class="card">
  <video controls preload="metadata">
    <source src="/videos/scene_aware_planner.mp4" type="video/mp4">
  Your browser does not support this video.
  </video>
</div>
<br>

Large Language Models (LLMs) trained using massive text datasets have recently shown promise in generating action plans for robotic agents from high level text queries. However, these models typically do not consider the robot's environment, resulting in generated plans that may not actually be executable, due to ambiguities in the planned actions or environmental constraints. In this paper, we propose an approach to generate environmentally-aware action plans that agents are better able to execute. Our approach involves integrating environmental objects and object relations as additional inputs into LLM action plan generation to provide the system with an awareness of its surroundings, resulting in plans where each generated action is mapped to objects present in the scene. We also design a novel scoring function that, along with generating the action steps and associating them with objects, helps the system disambiguate among object instances and take into account their states. We evaluated our approach using the VirtualHome simulator and the ActivityPrograms knowledge base and found that our system raised executability from 16.4% to 50.8% and correctness from 33.3% to 49.0% over the baseline from prior work.

[View the paper here](https://arxiv.org/abs/2210.04964), [code](https://github.com/hri-ironlab/scene_aware_language_planner), [demo](https://colab.research.google.com/drive/1WUtzFrI7pxsLoWs1PjqMZx5ewkBjKzOU?usp=sharing)

Cite this paper as:
<pre>
  <code>
    @article{gramopadhye2022generating,
    author = {Gramopadhye, Maitrey and Szafir, Daniel},
    title = {Generating Executable Action Plans with Environmentally-Aware Language Models},
    publisher = {arXiv},
    year = {2023}
    }
  </code>
</pre>
