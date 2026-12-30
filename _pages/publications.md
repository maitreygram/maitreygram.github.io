---
layout: archive
title: "Research"
permalink: /publications/
author_profile: true
description: "Publications by Maitrey Gramopadhye on human-robot interaction, robot task planning with language models, and augmented reality interfaces for robots."
---

You can also find my papers on [Google Scholar]({{ site.author.googlescholar }}).

## Conference Publications

{% assign pubs = site.publications | where: "kind", "publication" | sort: "order" %}
{% for pub in pubs %}
{% include publication-item.html pub=pub full=true %}
{% endfor %}

## Workshop Publications

{% assign pubs = site.publications | where: "kind", "workshop" | sort: "order" %}
{% for pub in pubs %}
{% include publication-item.html pub=pub full=true %}
{% endfor %}

<p class="pub__note"><sup>*</sup> Equal contribution</p>
