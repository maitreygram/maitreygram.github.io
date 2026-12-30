---
permalink: /
redirect_from:
  - /about/
  - /about.html
---

I am a PhD candidate in [Computer Science](https://cs.unc.edu) at the [University of North Carolina at Chapel Hill](https://www.unc.edu), advised by Prof. [Daniel Szafir](https://cs.unc.edu/person/daniel-szafir). I work on human-robot interaction and robot learning. In particular, my research is focused on making foundation-model plans executable on robots, and I build systems that let non-experts program long-horizon robot tasks.
{: .lead}

I am on the industry job market and am looking for **research scientist, applied scientist and research engineer roles** in the US. Please [reach out](mailto:maitrey@cs.unc.edu) if you think I can be a good fit.

## Current Research Focus

I am working on robot learning with people in the loop: studying how non-experts can guide learned robot policies through long, multi-step tasks, and how robots can improve from that guidance. I am also studying how different ways of programming a robot affect how well people and robots work together.

## Background

My professional journey includes research internships at [Honda Research Institute USA](https://usa.honda-ri.com), where I built systems that assist robot teleoperators. In 2025, I built an augmented reality system that shows robot operators the motion constraints for each step of an instruction manual, and in 2024, I developed [STEP](/publications/step). Before my graduate studies, I worked at AI Garage, Mastercard, on graph representation learning for fraud detection. I also interned at [Samsung Research Institute, Bangalore](https://research.samsung.com/sri-b), where I worked on real-time 3D object detection for mobile phones.

I received my MS in Computer Science from UNC Chapel Hill in 2023 and my BTech in Computer Science, with Honors, from the [Indian Institute of Technology, Bombay](https://www.iitb.ac.in) in 2020. My [undergraduate thesis](/thesis/BTP_Report_2.pdf), with Prof. [Ajit Rajwade](https://www.cse.iitb.ac.in/~ajitvr), was on 3D reconstruction in cryogenic electron microscopy. I also led the software team of the [IIT Bombay Mars Rover Team](https://iitbmartian.github.io), where I worked on building rovers capable of traversing Mars-like terrain.

## Selected Publications

{% assign pubs = site.publications | where: "kind", "publication" | sort: "order" %}
{% for pub in pubs %}
{% include publication-item.html pub=pub %}
{% endfor %}

<p class="pub__note"><sup>*</sup> Equal contribution</p>
